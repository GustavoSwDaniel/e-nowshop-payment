# e-nowshop-payment

Small Python package used by the e-nowshop order service to create and query payments. Part of the e-nowshop e-commerce study project; see the overview in [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user).

Status: academic/study project, not production.

## What it contains

- `orders/`: `BuildPayment(payment_type)` factory returning a payment order object for `PIX` or `CREDIT_CART`; order interface and Pix/credit-card order classes.
- `providers/pix.py`: Pix provider that calls the Mercado Pago REST API (`/v1/payments`) to create a payment, fetch it, cancel it and refund it. The access token is passed in by the caller.
- `providers/credit_card.py`: abstract interface only.
- `schema/order.py`, `exceptions.py`: data classes and `PaymentException`.

## Tech stack

Python 3.7+, `requests`, Poetry/setuptools packaging. A GitHub Actions workflow (`python-publish.yml`) builds and uploads the package to a package index when a release is created.

## Project structure

```
enowshop_payment/
  orders/       factory and order types
  providers/    Pix (Mercado Pago) and credit-card interfaces
  schema/       order schema
  exceptions.py
pyproject.toml, setup.py
```

## How to use

It is installed as a dependency by `e-nowshop-api-order` (`enowshop-payment`, pinned in its `pyproject.toml`). Build commands are defined in `pyproject.toml` and `setup.py`.

## Limitations

- Only Pix is implemented; the credit-card provider has abstract methods only.
- The Pix `cancel_order` URL does not include the payments path and is likely incorrect.
- The payment description is a fixed placeholder string.
- No tests.

## License

MIT, see `LICENSE`.
