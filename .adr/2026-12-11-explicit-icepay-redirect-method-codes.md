# Redirect only explicitly configured ICEPAY payment methods

- Date: 2026-12-11
- Status: Accepted

## Context
`LokiCheckout\Icepay\Payment\Redirect\RedirectResolver::resolve()` sent every order whose payment method code started with `icepay_` to the `icepay/payment/redirect` route. That prefix matches more than the payment methods this module supports. Any other method using the same prefix (a future ICEPAY method or one from a third-party module) would be redirected to a controller that relies on ICEPAY-specific payment data on the order.

## Decision
The resolver now matches against an explicit list of method codes, injected through the new constructor argument `methodCodes`. `etc/frontend/di.xml` lists the seven supported methods: `icepay_bancontact`, `icepay_creditcard`, `icepay_eps`, `icepay_ideal`, `icepay_onlineueberweisen`, `icepay_paypal` and `icepay_sofort`. This follows the existing `iconMapping` argument of `LokiCheckout\Icepay\Payment\Icon\IconResolver`. An allowlist was chosen over checking the method's module origin because it is explicit and easy to extend through DI.

## Consequences
- Backward compatibility: no break for existing callers. The new argument is optional. Without it the resolver redirects nothing.
- Changed method signatures: `RedirectResolver::__construct(UrlFactory $urlFactory)` → `__construct(UrlFactory $urlFactory, array $methodCodes = [])`
- Configuration, DB schema, DI, events, API: new DI argument `methodCodes` on `LokiCheckout\Icepay\Payment\Redirect\RedirectResolver` in `etc/frontend/di.xml`.
- Behavior: orders paid with an unknown `icepay_*` method code now follow the default Loki Checkout redirect flow instead of `icepay/payment/redirect`.

## Upgrade notes
If you added a new ICEPAY payment method that must be redirected to ICEPAY, add its code to the `methodCodes` argument of `LokiCheckout\Icepay\Payment\Redirect\RedirectResolver` in your own `etc/frontend/di.xml`.
