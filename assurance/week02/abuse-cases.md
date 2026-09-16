# Abuse cases — Juice Shop v20.0.0

## Mission

Every charge on a customer's account is for juice they put in their own basket, at the price the product page showed.

## Case 1

1. **Actor — who:** a customer with an ordinary account
2. **Capability — what they can already do:** can add juice to a basket, and can change fields in a request before it is sent
3. **Action — what they do with it:** change the price or quantity on a basket line so it no longer matches the 1.99 shown for Apple Juice (1000ml)
4. **Mission effect — what stops being true:** the amount we charge stops matching the amount the product page showed
5. **Impact — what it costs:** money we do not collect, and no receipt that shows what the shelf price was supposed to be

Because a customer with an ordinary account can change the price or quantity on a basket line so it no longer matches the 1.99 shown for Apple Juice (1000ml), the amount we charge stops matching the amount the product page showed, costing money we do not collect, and no receipt that shows what the shelf price was supposed to be.

## Case 2

1. **Actor — who:** someone who is not a customer at all
2. **Capability — what they can already do:** can open the sign-in page as many times as they like; two wrong passwords came back in under two hundredths of a second with the same message
3. **Action — what they do with it:** work through a list of email addresses and common passwords until one is accepted
4. **Mission effect — what stops being true:** charges start appearing against people who did not put that juice in a basket
5. **Impact — what it costs:** refunds we have to issue, and customers we can no longer tell apart from impostors

Because someone who is not a customer at all can work through a list of email addresses and common passwords until one is accepted, charges start appearing against people who did not put that juice in a basket, costing refunds we have to issue, and customers we can no longer tell apart from impostors.

## Case 3

1. **Actor — who:** a customer who has already signed in
2. **Capability — what they can already do:** can post review text that other customers' browsers will display; the product page already showed other people's reviews, and the shop sends no Content-Security-Policy
3. **Action — what they do with it:** leave text on a product that runs as soon as another signed-in customer opens that item
4. **Mission effect — what stops being true:** one customer is acted for by another, and the account holder cannot show it was not them
5. **Impact — what it costs:** orders we cannot prove were genuine, and no way to say how many people were affected

Because a customer who has already signed in can leave text on a product that runs as soon as another signed-in customer opens that item, one customer is acted for by another, and the account holder cannot show it was not them, costing orders we cannot prove were genuine, and no way to say how many people were affected.

## Case 4

1. **Actor — who:** a member of staff with routine access
2. **Capability — what they can already do:** can read order and account records as part of the job
3. **Action — what they do with it:** read and copy customer emails and order history well beyond what any task required
4. **Mission effect — what stops being true:** we lose the ability to say who has seen a customer's details, and we can no longer stand behind whose charges are whose
5. **Impact — what it costs:** a notification duty we cannot scope, and trust we do not get back

Because a member of staff with routine access can read and copy customer emails and order history well beyond what any task required, we lose the ability to say who has seen a customer's details, costing a notification duty we cannot scope, and trust we do not get back.

## Case 5

1. **Actor — who:** an automated client run by anyone
2. **Capability — what they can already do:** can request the search page repeatedly at no cost; `/rest/products/search?q=apple` answered with three products and no login
3. **Action — what they do with it:** send far more search and product requests than a person would, continuously
4. **Mission effect — what stops being true:** customers cannot put juice in a basket or complete a charge for as long as it lasts
5. **Impact — what it costs:** orders that go elsewhere, and staff time spent on something that was never a customer

Because an automated client run by anyone can send far more search and product requests than a person would, continuously, customers cannot put juice in a basket or complete a charge for as long as it lasts, costing orders that go elsewhere, and staff time spent on something that was never a customer.

## Case 6

1. **Actor — who:** a customer who wants a refund
2. **Capability — what they can already do:** can place a genuine order and later deny it; sign-in proof is a JWT in JSON, and I found no sign-in history a customer could later read
3. **Action — what they do with it:** place an order, receive the juice, then claim the account was used by someone else
4. **Mission effect — what stops being true:** we cannot show which sign-in placed the charge
5. **Impact — what it costs:** refunds we cannot contest, with no evidence either way

Because a customer who wants a refund can place an order, receive the juice, then claim the account was used by someone else, we cannot show which sign-in placed the charge, costing refunds we cannot contest, with no evidence either way.
