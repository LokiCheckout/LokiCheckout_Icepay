# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.7] - 20 December 2026
### Fixed
- Only the seven ICEPAY payment methods supported by this module (bancontact, creditcard, eps, ideal, onlineueberweisen, paypal, sofort) are redirected to ICEPAY; orders with any other `icepay_*` method code now follow the default checkout redirect instead of failing on missing ICEPAY data
- ICEPAY payment method icons no longer carry an XML prolog or external DOCTYPE, so they render cleanly when inlined in the checkout

## [2.0.6] - 26 November 2026
### Fixed
- Placing an order with any ICEPAY payment method now redirects the customer to ICEPAY, instead of failing with a TypeError for every order
- ICEPAY payment method icons are now rendered inline in the checkout instead of showing up as broken images (and no longer clash with other modules registering under the generic `empty-payment` resolver name)

## [2.0.5] - 08 November 2026
### Fixed
- Remove PHP 8.1 support, add PHP 8.5 support

## [2.0.4] - 01 October 2025
### Fixed
- SSimplify image rendering

## [2.0.3] - 30 September 2025
### Fixed
- Copy generic CI/CD files
- Update MODULE.json
- Update README

## [2.0.2] - 24 September 2025
### Fixed
- Implement new imageRenderer

## [2.0.1] - 29 August 2025
### Fixed
- Add CI files
- Replace yireo/opensearch with yireo/opensearch-dummy in Gitlab CI

## [2.0.0] - 22 July 2025
### Fixed
- Rename PHP namespace from `Yireo_Loki*` to `Loki*`
- Rename composer package from `yireo/magento2-loki*` to `loki/magento2*`
- Update CI file
- Bump loki/magento2-field-components to major 2.0
- Bump `LokiCheckout_Core` to 2.0.0

## [1.0.1] - 18 June 2025
### Fixed
- Icon for `icepay_onlineueberweisen`

## [1.0.0] - 22 May 2025
### Initial release
- Payment redirect
- Payment icons
