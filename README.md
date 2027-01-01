# FORME inventory demo

An offline demonstration of the inventory interface from a three-person shopping system. I worked on products, inventory and low-stock alerts. This standalone version uses an in-memory adapter and sample products. It does not contact Firestore or run the original Express server.

## Run
Open index.html in a browser. No account or package installation is required. Reset sample data or reload to discard changes.

## Reproduce the checks
1. Start the two-editor example. Both editors begin at eight units. Save the old form after the first change. The adapter simulates a 409 conflict and preserves six units. Reload and save five to trigger the alert.
2. Reset. Open the Travel pouch update. Negative values should fail validation. Save 12 and check that the alert disappears.
3. Reset and search by product name or filter by stock status.

![Inventory and low-stock alerts](inventory.png)

The browser tests covered the conflict, recovery, quantity validation and reset at 320, 390 and 1366 pixels. Server-side behaviour requires a separate test against the original backend.
