# API Contract (Cloud Functions)

These endpoints define how the frontends interact with backend logic.
Implement critical transitions here to ensure validation and consistent audit logs.

## Conventions
- All endpoints require auth (Firebase ID token).
- Supplier endpoints require org role.
- Restaurant endpoints require mapped customer access.
- Responses are JSON and include `ok: boolean`.
- All status changes must create an audit log entry.

---

## Orders

### POST /api/orders/create  (Restaurant)
Request:
- orgId
- customerId
- delivery: {date, windowKey, addressText, location, notes}
- items: [{productId, qty, unit, notes}]
Response:
- ok, orderId, orderNumber, status

### GET /api/orders/list (Restaurant)
Query:
- orgId, customerId
Response:
- ok, orders[]

### GET /api/orders/get (Restaurant/Supplier)
Query:
- orgId, orderId
Response:
- ok, order + items + substitutions summary

### POST /api/orders/updateStatus (Supplier/Driver)
Request:
- orgId, orderId, status, note?
Response:
- ok, order

### POST /api/orders/assign (Supplier)
Request:
- orgId, orderId
- assigned: {salesUserId?, warehouseUserId?, driverUserId?}
Response:
- ok

---

## Substitutions

### POST /api/substitutions/propose (Supplier)
Request:
- orgId, orderId, itemId
- proposedProductIds[]
- messageToCustomer
Response:
- ok, substitutionId, orderStatus (NEEDS_APPROVAL)

### POST /api/substitutions/approve (Restaurant)
Request:
- orgId, orderId, substitutionId
- chosenProductId
- chosenQty? (optional)
Response:
- ok, orderStatus (CONFIRMED or still NEEDS_APPROVAL if other pending)

### POST /api/substitutions/decline (Restaurant)
Request:
- orgId, orderId, substitutionId
- action: 'CANCEL_ITEM' | 'REQUEST_NEW_OPTIONS'
Response:
- ok

---

## Packing

### POST /api/packing/setItemPacked (Warehouse)
Request:
- orgId, orderId, itemId
- packed: boolean
Response:
- ok

### POST /api/packing/markOrderReady (Warehouse)
Request:
- orgId, orderId
Response:
- ok, orderStatus READY

---

## Delivery

### POST /api/delivery/markOutForDelivery (Dispatch)
Request:
- orgId, orderId, driverUserId
Response:
- ok, deliveryId

### POST /api/delivery/markDelivered (Driver)
Request:
- orgId, orderId, proof? {photos[], receiverName, receiverPhone}
Response:
- ok, orderStatus DELIVERED

### POST /api/delivery/customerConfirm (Restaurant)
Request:
- orgId, orderId
- result: 'RECEIVED' | 'PROBLEM'
Response:
- ok
- if PROBLEM: returns issueCreateLink or issueId

---

## Issues

### POST /api/issues/create (Restaurant)
Request:
- orgId, orderId, customerId
- type
- items[]
- photos[] (uploaded first)
- note
Response:
- ok, issueId

### POST /api/issues/resolve (Supplier)
Request:
- orgId, issueId
- status: APPROVED_REPLACE|APPROVED_CREDIT|REJECTED|RESOLVED
- resolutionNote
Response:
- ok

---

## Messaging (Mode A + Mode B)

### POST /api/messages/compose (Supplier)
Request:
- orgId, templateKey, params, customerPhone
Response:
- ok, text, clickToWhatsAppUrl

### POST /api/whatsapp/webhook (Mode B)
- WhatsApp webhook receiver (verify token, parse inbound messages)

### POST /api/whatsapp/sendTemplate (Mode B)
Request:
- orgId, toPhone, templateKey, params
Response:
- ok
