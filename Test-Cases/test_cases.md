# SauceDemo – Manual Test Cases

## Test Environment
- Website: SauceDemo
- Browser: Google Chrome
- Testing Type: Manual Testing

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Login with valid credentials | User should log in successfully | Login successful | Pass |
| TC-002 | Login with invalid credentials | Error message should appear | Error displayed | Pass |
| TC-003 | Check product information | Product names, images and prices should appear | Information displayed correctly | Pass |
| TC-004 | Add products to cart | Cart count should update | Cart updated correctly | Pass |
| TC-005 | Remove product from cart | Selected product should be removed | Product removed successfully | Pass |
| TC-006 | Product sorting | Products should follow selected sorting order | Sorting worked correctly | Pass |
| TC-007 | Empty checkout form | Validation error should appear | First missing field was reported | Pass |
| TC-008 | Checkout with short postal code | Application response should be checked against requirements | Short value was accepted | Observation |
| TC-009 | Verify order calculations | Item total plus tax should equal final total | Calculation was correct | Pass |
| TC-010 | Complete checkout | Order confirmation should appear | Confirmation appeared on retest | Pass |

## Additional Observations

- Checkout validation was performed sequentially.
- A short postal code was accepted; requirements were not available to confirm whether this was a defect.
- A Permission Policy console message was observed.
- A temporary HTTP 401 response was observed but disappeared after refreshing.

## Conclusion

The application behaved as expected in the tested scenarios. No reproducible functional defects were confirmed.
