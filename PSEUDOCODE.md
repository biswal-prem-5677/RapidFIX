# Pseudocode for the interesting parts

## Message match
```
key = location.hash without "#"
page = TRADES[key] or default
headline = "24/7 " + page.name + " in " + city + ". " + page.promise
fill bullets, issue dropdown, safety steps and price table from page
```

## Order lifecycle
```
stages = Booked -> Tech assigned -> On the way -> Arrived -> Working -> Completed
on booking:   save order, send to backend, notify customer
every 2 s:    if backend is configured: ask backend for latest status
              else: advance stage from elapsed time (demo mode)
on stage change: add notification, update timeline, (backend) text the customer
```

## Shop total (same formula in browser and server)
```
subtotal = sum(price(item, new or refurbished) * qty)
delivery = 0 if standard and subtotal >= 99 else fee[speed]
install  = 89 if requested
discount = 10% of subtotal if code == SHOP10
tax      = 8% of (subtotal - discount + install)
total    = subtotal - discount + install + tax + delivery
```
The server recomputes the total, so the browser's number is only for display.

## Stripe payment
```
browser -> backend: "create checkout" (order id, items)
backend: total = recompute from price table; create Stripe session; return URL
browser: redirect to Stripe
Stripe -> browser: back to site with session id
browser -> backend: "verify" (session id, order id)
backend: ask Stripe if the session is paid and belongs to that order; mark paid; send SMS
```

## Live tracking
```
technician page: watch GPS; every 5 s send (order id, lat, lng) to backend
customer map:    every 3 s ask backend for latest point for the order
                 draw customer, technician, route line; distance = haversine; ETA = distance / speed
fallback:        no GPS shared -> simulated technician moving toward the customer (demo)
```

## Dispatcher
```
load orders with the admin key
on status change: backend writes the cell and texts the customer
customer's tracker and notifications pick it up on their next refresh
```
