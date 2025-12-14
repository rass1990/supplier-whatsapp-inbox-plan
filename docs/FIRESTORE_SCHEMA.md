# Firestore Schema (Final)

This is the source of truth for implementation. Keep field names stable.

## Multi-tenant
All operational data lives under `orgs/{orgId}/...`

## Core collections
- orgs
- orgs/{orgId}/users
- orgs/{orgId}/customers
- orgs/{orgId}/products
- orgs/{orgId}/substitutionGroups
- orgs/{orgId}/orders
- orgs/{orgId}/deliveries
- orgs/{orgId}/issues
- orgs/{orgId}/auditLogs

## orders/{orderId}
- orderNumber: number (sequential per org)
- source: 'WEB_LINK' | 'WHATSAPP' | 'MANUAL'
- customerId: string
- customerNameSnapshot: string
- branchId: string
- status: string (see statuses doc)
- delivery:
  - date: 'YYYY-MM-DD'
  - windowKey: string
  - addressText: string
  - location: GeoPoint
  - notes: string
- assigned:
  - salesUserId: string|null
  - warehouseUserId: string|null
  - driverUserId: string|null
- timestamps:
  - createdAt: Timestamp
  - confirmedAt?: Timestamp
  - packedAt?: Timestamp
  - outForDeliveryAt?: Timestamp
  - deliveredAt?: Timestamp
  - closedAt?: Timestamp
- flags:
  - hasSubstitutionPending: bool
  - hasIssueOpen: bool
- lastUpdatedAt: Timestamp
- lastUpdatedByUserId: string

### orders/{orderId}/items/{itemId}
- productId: string
- nameSnapshot: string
- qty: number
- unit: string
- notes: string
- fulfillmentStatus: REQUESTED|AVAILABLE|OUT_OF_STOCK|SUBSTITUTED|CANCELLED
- substitution:
  - chosenProductId?: string
  - chosenNameSnapshot?: string
  - chosenQty?: number

### orders/{orderId}/substitutions/{subId}
- itemId: string
- proposedProductIds: string[]
- messageToCustomer: string
- status: PENDING|APPROVED|DECLINED
- createdAt: Timestamp
- decidedAt?: Timestamp

## issues/{issueId}
- orderId: string
- customerId: string
- type: MISSING|DAMAGED|WRONG_ITEM|QUALITY
- items: [{productId, nameSnapshot, qty, unit, note}]
- photos: string[] (storage urls)
- status: OPEN|UNDER_REVIEW|APPROVED_REPLACE|APPROVED_CREDIT|REJECTED|RESOLVED
- resolutionNote: string
- createdAt: Timestamp
- updatedAt: Timestamp

## auditLogs/{logId}
- entityType: ORDER|ISSUE|PRODUCT|CUSTOMER
- entityId: string
- action: string
- actorUserId: string
- createdAt: Timestamp
- meta: map (small, avoid huge blobs)
