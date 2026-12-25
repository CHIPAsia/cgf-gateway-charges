# Changelog

## 1.0.1 - 2026-12-25

- Fixed: resolve subscription gateway charges from the purchase products already prepared by CHIP for Gravity Forms, including trial and setup-fee amounts.
- Fixed: do not append fixed or minimum charges when the resolved fee base is zero (free-trial authorisations).
- Fixed: apply `pass_lowest_charges` only when a percentage or fixed fee is otherwise due.
- Fixed: initialize charge settings and guard missing line items to avoid undefined-variable warnings.

## 1.0.0

- Initial release.
