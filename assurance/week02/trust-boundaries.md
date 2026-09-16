# Trust boundaries — Juice Shop v20.0.0

Observed on 2026-09-15 against `bkimminich/juice-shop:v20.0.0` bound to `127.0.0.1:3000`. Six of seven arrows on `dfd-v1.0` cross a zone. They fall into three distinct boundaries. Two arrows running the same way between the same pair of zones are one boundary; the opposite direction is a different one.

## 1. User's browser → Application server

**What crosses:** email address and password; search terms, product id, and basket line items; profile image file.

**Why is this a real boundary? What is the far side taking on trust?**

Everything arriving here was composed on a machine the university does not control. I typed an email and password into `/rest/user/login` and `/api/Users` from this laptop; the login service is assuming those values were typed by the person they belong to. The storefront is assuming the `q` on `/rest/products/search`, the product id on `/api/Products/1`, and any later basket fields still mean what the page asked for. A customer can edit all of that before it is sent. The profile-image POST to `/profile/image/file` is the same fence: the server is taking on trust that the bytes are a picture the account holder meant to attach.

**How confident are you, and what would settle it?**

Confident this is a boundary — I crossed it myself with register, search, and an item open, and the login JSON came back only after I sent an email and password I chose. Less confident about how much the far side re-checks basket contents. I never placed an order, so I do not know whether the server looks up the shelf price for Apple Juice (1.99) or accepts a price sent with the request. Watching one checkout call, and seeing whether the total is computed from the catalog row, would settle it.

## 2. Application server → User's browser

**What crosses:** JWT in the JSON body; product names, prices, and review text.

**Why is this a real boundary? What is the far side taking on trust?**

The direction matters. After `POST /rest/user/login` the server handed back `authentication.token`, `bid`, and `umail` in JSON. There was no `Set-Cookie` header. That token is the thing that later proves who the customer is, and it is released into a browser the university does not control — where any script on the page can reach whatever the page stored. Command 3 showed no `Content-Security-Policy` on `/`, so the page places no restriction on which scripts may run. The same outbound crossing also carries catalog JSON and review text from other customers (`/rest/products/1/reviews`), which the customer's browser will display.

**How confident are you, and what would settle it?**

Confident about the missing header because I checked it by hand (`that protection is not being sent`). Confident the login proof is a JWT in JSON, not a cookie, because I read the response headers and body. Not confident about where the Angular app parks the token after that — I would need to watch local storage in the browser after a UI sign-in. Cookie flags are the wrong follow-up here; they would only matter if a `Set-Cookie` line appeared.

## 3. Application server → Data store

**What crosses:** product, account, and order records; image bytes written to disk.

**Why is this a real boundary? What is the far side taking on trust?**

The SQLite catalog and the uploads directory sit still. They trust that anything the application asks for has already been authorised. After login I retrieved basket 6 with `UserId` 24 and an empty `Products` list; search returned Apple Juice at 1.99. Those reads went through the storefront process. The database has no way to tell a query raised by that signed-in customer from one assembled out of text the customer typed. Uploaded files are the same far side of the fence: `/assets/public/images/uploads/default.svg` returned 200 with no login, so the store is serving whatever the application wrote there. Co-location in one container does not remove the assumption. The store still cannot tell a legitimate write from a query the application built on the customer's behalf.

**How confident are you, and what would settle it?**

Least confident of the three. I never observed the SQL, and I never uploaded a file of my own — only that the upload routes exist (`POST /profile/image/file` returned 400 without a file) and that the default image is served to anyone. This rests partly on how applications of this kind are built, and partly on the JSON I did see. Reading the data-access path, or watching a single order row being written, would settle it in minutes.
