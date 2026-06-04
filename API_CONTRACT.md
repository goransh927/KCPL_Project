# API_CONTRACT.md

## Purpose

This document defines the Phase 1 API contract for the KCPL Hospitality Platform.

## Base Rules

- base path: `/api/v1`
- content type: `application/json`
- auth required for all staff endpoints unless explicitly marked public
- all write endpoints should support `Idempotency-Key`
- all operational endpoints should carry outlet and device context

## Common Headers

- `Authorization: Bearer <token>`
- `X-Outlet-Id: <uuid>`
- `X-Device-Id: <uuid>`
- `X-Correlation-Id: <uuid>`
- `Idempotency-Key: <uuid>` for writes

## Standard Success Shape

```json
{
  "data": {},
  "meta": {
    "correlationId": "uuid",
    "timestamp": "2026-06-03T10:15:30Z"
  }
}
```

## Standard Error Shape

```json
{
  "error": {
    "code": "ORDER_NOT_EDITABLE",
    "message": "Order is no longer editable.",
    "details": [],
    "correlationId": "uuid"
  }
}
```

## 1. Auth APIs

### POST `/api/v1/auth/login`

## Request

```json
{
  "login": "manager.outlet1",
  "password": "secret"
}
```

## Response `200`

```json
{
  "data": {
    "accessToken": "jwt-or-session-token",
    "refreshToken": "refresh-token",
    "user": {
      "id": "uuid",
      "name": "Outlet Manager",
      "roles": ["MANAGER"]
    }
  },
  "meta": {
    "correlationId": "uuid"
  }
}
```

### POST `/api/v1/auth/pin-login`

## Request

```json
{
  "userId": "uuid",
  "pin": "1234"
}
```

## Response `200`

```json
{
  "data": {
    "reauthenticated": true
  }
}
```

## 2. Outlet and Device APIs

### POST `/api/v1/devices/register`

## Request

```json
{
  "deviceCode": "POS-T1",
  "outletId": "uuid",
  "displayName": "Counter 1 Terminal"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "deviceCode": "POS-T1",
    "outletId": "uuid",
    "status": "ACTIVE"
  }
}
```

## 3. Menu APIs

### GET `/api/v1/menu`

Query params:

- `channel`
- `outletId` optional if header already present

## Response `200`

```json
{
  "data": {
    "categories": [
      {
        "id": "uuid",
        "name": "Beverages",
        "items": [
          {
            "id": "uuid",
            "name": "Masala Tea",
            "variants": [
              {
                "id": "uuid",
                "name": "Regular",
                "price": "40.00",
                "currency": "INR"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### POST `/api/v1/items`

## Request

```json
{
  "categoryId": "uuid",
  "name": "Masala Tea",
  "code": "ITEM-001",
  "description": "Freshly brewed tea",
  "active": true
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "name": "Masala Tea",
    "active": true
  }
}
```

### POST `/api/v1/items/{itemId}/variants`

## Request

```json
{
  "name": "Regular",
  "sku": "TEA-REG",
  "basePrice": "40.00",
  "currency": "INR"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "itemId": "uuid",
    "name": "Regular"
  }
}
```

## 4. Order APIs

### POST `/api/v1/orders`

## Request

```json
{
  "channel": "DINE_IN",
  "tableId": "uuid",
  "coverCount": 3,
  "customerPhone": "9876543210"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "status": "OPEN",
    "channel": "DINE_IN",
    "tableId": "uuid",
    "totals": {
      "subTotal": "0.00",
      "tax": "0.00",
      "grandTotal": "0.00",
      "currency": "INR"
    }
  }
}
```

### GET `/api/v1/orders/{orderId}`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "OPEN",
    "channel": "DINE_IN",
    "items": []
  }
}
```

### POST `/api/v1/orders/{orderId}/items`

## Request

```json
{
  "itemVariantId": "uuid",
  "quantity": 2,
  "addons": [
    {
      "addonId": "uuid",
      "quantity": 1
    }
  ],
  "modifiers": ["Less sugar"]
}
```

## Response `200`

```json
{
  "data": {
    "orderId": "uuid",
    "itemId": "uuid",
    "totals": {
      "subTotal": "80.00",
      "tax": "4.00",
      "grandTotal": "84.00",
      "currency": "INR"
    }
  }
}
```

### POST `/api/v1/orders/{orderId}/hold`

## Request

```json
{
  "reason": "Customer requested pause"
}
```

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "HELD"
  }
}
```

### POST `/api/v1/orders/{orderId}/recall`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "OPEN"
  }
}
```

### POST `/api/v1/orders/{orderId}/send-kot`

## Request

```json
{
  "itemIds": ["uuid", "uuid"]
}
```

## Response `200`

```json
{
  "data": {
    "orderId": "uuid",
    "kotTicketIds": ["uuid"],
    "status": "KOT_SENT"
  }
}
```

## 5. Billing APIs

### POST `/api/v1/orders/{orderId}/generate-bill`

## Response `201`

```json
{
  "data": {
    "billId": "uuid",
    "billNumber": "FY26-OUT01-000123",
    "status": "GENERATED",
    "totals": {
      "subTotal": "80.00",
      "tax": "4.00",
      "grandTotal": "84.00",
      "currency": "INR"
    }
  }
}
```

### GET `/api/v1/bills/{billId}`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "billNumber": "FY26-OUT01-000123",
    "status": "GENERATED",
    "items": [],
    "payments": []
  }
}
```

### POST `/api/v1/bills/{billId}/apply-discount`

## Request

```json
{
  "discountType": "PERCENTAGE",
  "value": "10.00",
  "reason": "Manager approved courtesy discount"
}
```

## Response `200`

```json
{
  "data": {
    "billId": "uuid",
    "discountApplied": true,
    "totals": {
      "subTotal": "80.00",
      "tax": "3.60",
      "grandTotal": "75.60",
      "currency": "INR"
    }
  }
}
```

### POST `/api/v1/bills/{billId}/settle`

## Request

```json
{
  "payments": [
    {
      "mode": "CASH",
      "amount": "75.60",
      "currency": "INR",
      "reference": null
    }
  ]
}
```

## Response `200`

```json
{
  "data": {
    "billId": "uuid",
    "status": "SETTLED",
    "payments": [
      {
        "id": "uuid",
        "mode": "CASH",
        "amount": "75.60"
      }
    ],
    "settledAt": "2026-06-03T10:15:30Z"
  }
}
```

### POST `/api/v1/bills/{billId}/reprint`

## Request

```json
{
  "reason": "Customer requested duplicate receipt"
}
```

## Response `200`

```json
{
  "data": {
    "billId": "uuid",
    "reprintAccepted": true
  }
}
```

### POST `/api/v1/bills/{billId}/void`

## Request

```json
{
  "reason": "Incorrect table billed",
  "approvalCode": "MANAGER-PIN-OK"
}
```

## Response `200`

```json
{
  "data": {
    "billId": "uuid",
    "status": "VOIDED"
  }
}
```

### POST `/api/v1/bills/{billId}/refund`

## Request

```json
{
  "amount": "75.60",
  "reason": "Item quality complaint"
}
```

## Response `200`

```json
{
  "data": {
    "billId": "uuid",
    "refundId": "uuid",
    "status": "REFUNDED_PARTIAL"
  }
}
```

## 6. Inventory APIs

### POST `/api/v1/raw-materials`

## Request

```json
{
  "name": "Tea Leaves",
  "unitId": "uuid",
  "parLevel": "5.000"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "name": "Tea Leaves"
  }
}
```

### POST `/api/v1/recipes`

## Request

```json
{
  "itemVariantId": "uuid",
  "lines": [
    {
      "rawMaterialId": "uuid",
      "quantity": "0.015"
    }
  ]
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "itemVariantId": "uuid"
  }
}
```

### GET `/api/v1/stock-balances`

Query params:

- `outletId`
- `lowStockOnly`

## Response `200`

```json
{
  "data": [
    {
      "rawMaterialId": "uuid",
      "rawMaterialName": "Tea Leaves",
      "availableQuantity": "3.500",
      "unit": "kg",
      "lowStock": true
    }
  ]
}
```

### POST `/api/v1/stock-counts`

## Request

```json
{
  "countType": "DAY_END",
  "lines": [
    {
      "rawMaterialId": "uuid",
      "countedQuantity": "3.250"
    }
  ]
}
```

## Response `201`

```json
{
  "data": {
    "stockCountId": "uuid",
    "status": "RECORDED"
  }
}
```

### POST `/api/v1/wastage-logs`

## Request

```json
{
  "rawMaterialId": "uuid",
  "quantity": "0.100",
  "reason": "Spillage"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "recorded": true
  }
}
```

## 7. Purchases and Approvals APIs

### POST `/api/v1/vendors`

## Request

```json
{
  "name": "Fresh Supply Co",
  "phone": "9876543210",
  "gstin": "18ABCDE1234F1Z5"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "name": "Fresh Supply Co"
  }
}
```

### POST `/api/v1/purchase-orders`

## Request

```json
{
  "vendorId": "uuid",
  "lines": [
    {
      "rawMaterialId": "uuid",
      "quantity": "10.000",
      "unitPrice": "400.00"
    }
  ]
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "status": "DRAFT"
  }
}
```

### POST `/api/v1/purchase-orders/{poId}/submit`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "SUBMITTED",
    "approvalRequestId": "uuid"
  }
}
```

### POST `/api/v1/goods-receipts`

## Request

```json
{
  "purchaseOrderId": "uuid",
  "lines": [
    {
      "rawMaterialId": "uuid",
      "receivedQuantity": "10.000",
      "receivedUnitPrice": "420.00"
    }
  ]
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "status": "RECORDED",
    "priceVarianceDetected": true
  }
}
```

### POST `/api/v1/approvals/{approvalId}/approve`

## Request

```json
{
  "remark": "Approved after review"
}
```

## Response `200`

```json
{
  "data": {
    "approvalId": "uuid",
    "status": "APPROVED"
  }
}
```

### POST `/api/v1/approvals/{approvalId}/reject`

## Request

```json
{
  "remark": "Price mismatch not acceptable"
}
```

## Response `200`

```json
{
  "data": {
    "approvalId": "uuid",
    "status": "REJECTED"
  }
}
```

## 8. CRM APIs

### GET `/api/v1/customers`

Query params:

- `q`
- `tag`
- `page`
- `size`

## Response `200`

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Rahul Das",
      "phone": "9876543210",
      "lifetimeSpend": "12450.00",
      "lifetimeVisits": 18
    }
  ]
}
```

### GET `/api/v1/customers/{customerId}`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "name": "Rahul Das",
    "phone": "9876543210",
    "tags": ["VIP"],
    "lifetimeSpend": "12450.00",
    "lifetimeVisits": 18,
    "lastVisitAt": "2026-06-02T18:30:00Z"
  }
}
```

### POST `/api/v1/customers/{customerId}/tags`

## Request

```json
{
  "tag": "VIP",
  "reason": "Frequent high-value repeat guest"
}
```

## Response `200`

```json
{
  "data": {
    "customerId": "uuid",
    "tagApplied": true
  }
}
```

### POST `/api/v1/customers/merge`

## Request

```json
{
  "sourceCustomerId": "uuid",
  "targetCustomerId": "uuid",
  "reason": "Duplicate phone capture across channels"
}
```

## Response `200`

```json
{
  "data": {
    "merged": true,
    "targetCustomerId": "uuid"
  }
}
```

### POST `/api/v1/manual-redemptions`

## Request

```json
{
  "customerId": "uuid",
  "memberProfileId": "uuid",
  "billId": "uuid",
  "benefitDescription": "Free tea as member benefit",
  "benefitValue": "40.00",
  "verifiedVia": "QR"
}
```

## Response `201`

```json
{
  "data": {
    "id": "uuid",
    "recorded": true
  }
}
```

## 9. Aggregator Inbox APIs

### GET `/api/v1/aggregator/orders`

Query params:

- `status`

## Response `200`

```json
{
  "data": [
    {
      "id": "uuid",
      "source": "SWIGGY",
      "externalOrderId": "SW12345",
      "status": "RECEIVED",
      "totalAmount": "320.00"
    }
  ]
}
```

### POST `/api/v1/aggregator/orders/{aggregatorOrderId}/accept`

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "ACCEPTED"
  }
}
```

### POST `/api/v1/aggregator/orders/{aggregatorOrderId}/reject`

## Request

```json
{
  "reason": "Item unavailable"
}
```

## Response `200`

```json
{
  "data": {
    "id": "uuid",
    "status": "REJECTED"
  }
}
```

## 10. Reporting APIs

### GET `/api/v1/reports/sales-summary`

Query params:

- `from`
- `to`
- `outletId`

## Response `200`

```json
{
  "data": {
    "grossSales": "125000.00",
    "netSales": "118400.00",
    "billCount": 210,
    "averageBillValue": "563.81",
    "currency": "INR"
  }
}
```

### GET `/api/v1/reports/top-items`

## Response `200`

```json
{
  "data": [
    {
      "itemId": "uuid",
      "itemName": "Masala Tea",
      "quantitySold": 180
    }
  ]
}
```

## 11. Sync APIs

### POST `/api/v1/sync/commands`

This is the core offline replay endpoint.

## Request

```json
{
  "commandId": "uuid",
  "commandType": "ORDER_ADD_ITEM",
  "aggregateId": "uuid",
  "occurredAt": "2026-06-03T10:15:30Z",
  "payload": {
    "itemVariantId": "uuid",
    "quantity": 2
  }
}
```

## Response `200`

```json
{
  "data": {
    "commandId": "uuid",
    "status": "APPLIED",
    "result": {
      "orderId": "uuid",
      "totals": {
        "subTotal": "80.00",
        "tax": "4.00",
        "grandTotal": "84.00",
        "currency": "INR"
      }
    }
  }
}
```

## Response `409`

```json
{
  "error": {
    "code": "SYNC_CONFLICT",
    "message": "Command conflicts with current server state.",
    "details": [
      {
        "field": "aggregateId",
        "message": "Order already settled."
      }
    ],
    "correlationId": "uuid"
  }
}
```

## 12. Audit APIs

### GET `/api/v1/audit/events`

Query params:

- `subjectType`
- `subjectId`
- `outletId`
- `from`
- `to`

## Response `200`

```json
{
  "data": [
    {
      "id": "uuid",
      "eventType": "bill.voided",
      "subjectType": "Bill",
      "subjectId": "uuid",
      "actorUserId": "uuid",
      "reason": "Incorrect table billed",
      "occurredAt": "2026-06-03T10:15:30Z"
    }
  ]
}
```

## 13. Error Code Seed List

- `AUTH_INVALID_CREDENTIALS`
- `AUTH_PIN_INVALID`
- `PERMISSION_DENIED`
- `OUTLET_SCOPE_DENIED`
- `DEVICE_NOT_REGISTERED`
- `ORDER_NOT_FOUND`
- `ORDER_NOT_EDITABLE`
- `ORDER_ALREADY_HELD`
- `KOT_NOT_REQUIRED`
- `BILL_NOT_FOUND`
- `BILL_ALREADY_SETTLED`
- `BILL_ALREADY_VOIDED`
- `PAYMENT_AMOUNT_MISMATCH`
- `INSUFFICIENT_APPROVAL`
- `RECIPE_NOT_FOUND`
- `STOCK_COUNT_INVALID`
- `CUSTOMER_NOT_FOUND`
- `DUPLICATE_CUSTOMER`
- `APPROVAL_ALREADY_RESOLVED`
- `SYNC_CONFLICT`
- `IDEMPOTENCY_REPLAY_MISMATCH`
