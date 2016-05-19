# Version 0.1.0

[https://api.iamport.kr](https://api.iamport.kr) authenticate, payments 구현

* authenticate
  * POST /users/getToken

* payments
  * GET /payments/{imp_uid}
  * GET /payments/find/{merchant_uid}
  * GET /payments/status/{payment_status}
  * POST /payments/cancel