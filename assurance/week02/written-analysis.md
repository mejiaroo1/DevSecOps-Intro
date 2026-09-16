# Written analysis — Lab 2 Threat Model v1.0

## Reference

- **Fork URL:** https://github.com/mejiaroo1/DevSecOps-Intro
- **Commit hash — all forty characters:** 46487e625c8f06c92a9c80218af1f657db8ddfe9
- **Repository visibility:** Public
- **Collaborators:** none
- **Declared AI use:** an assistant helped draft file layout and wording from my Docker observations and Lab 1 notes; the mission sentence, the STRIDE ticks, and the confidence claims are based on the v20.0.0 run (register, search, open Apple Juice, login JSON, CSP curl) and are not copied from the print example

## 1. Which of your abuse cases are supported by evidence you gathered, and which rest on reasoning about the design?

Cases 2 and 3 rest partly on evidence. Two wrong-password posts to `/rest/user/login` both returned `401` in about 0.01–0.02s with the same sentence, which is what makes the guessing in case 2 cheap to start; I did not walk a password list, so the “until one is accepted” half is still a claim about weak passwords, not a measurement. Command 3 showed no Content-Security-Policy header, and `/rest/products/1/reviews` already returns other customers' text onto a product page, which is what makes the injected script in case 3 unrestricted. Case 6 is mixed: I did see a JWT in JSON with no `Set-Cookie` and no sign-in history I could read, which is the trail the refund story needs; I never placed an order, so the “receive the juice then deny it” step is reasoning. Case 1 rests entirely on reasoning: I never observed an order request, so the claim that a price or quantity is accepted as sent is an assumption about how the application is built. Case 5 is reasoning about volume — search worked without a login, but I did not send more traffic than a person would. Case 4 describes staff behaviour I have no visibility into at all.

## 2. What does STRIDE not surface for this target?

STRIDE asks what an actor could do to each element. It does not ask what happens when nothing goes wrong — an authorised person doing an authorised thing at a volume nobody intended is invisible to all six categories. Search answering `q=apple` with three products is a normal storefront read; flooding it is still that read. It treats elements one at a time, so a chain that is harmless at every step and damaging end to end appears nowhere in my table: posting a review (storefront), another customer opening the item (browser), and a charge landing on their account (catalog) is three ticks that never meet. Case 4 is only in the abuse list because I added it after the STRIDE pass returned nothing for a staff member doing the job as written. Case 5 is the same kind of miss: denial of service stayed unticked because I refused to flood, and STRIDE has no box for “the allowed request, too often.”

## 3. Which trust boundary are you least confident about, and what would settle it?

The application server to data store boundary. I never saw a query. I saw JSON the storefront produced from that store — Apple Juice at 1.99, basket 6 tied to user 24, an empty order history — and I saw `/assets/public/images/uploads/default.svg` served with no login. The justification that SQLite trusts whatever the application asks is still a claim about how applications of this kind are usually built, plus co-location in one container, rather than an observation of this one's data-access path. Reading that path, or watching a single order row being written, would settle it in minutes. I am more confident about browser to server (I sent the email and password) and server to browser (I read the JWT and the missing CSP header).

## 4. If this system had twice as many users, which case moves up your list, and why?

Twice the users changes the ranking, not the list. Case 5 gets cheaper for the actor and harder to notice, because the same request volume is a smaller share of what is now normal. Case 2 gets more attractive because there are more accounts to guess against, and the login page still showed no delay on a failure. Case 1 does not change in likelihood at all, but its impact doubles: every under-priced basket costs more when there are more baskets. Case 3's blast radius grows with the number of people who open a product and its reviews. Nothing in the diagram changes. What changes is which line I would put first — I would put case 5 ahead of case 1, because volume hides in growth and a price-tamper still needs someone to bother editing a field.
