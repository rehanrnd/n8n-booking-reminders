# Booking reminders (n8n)

Each afternoon, emails tomorrow's customers one by one, marks each as reminded and sends the owner a summary.

![flow](flow.png)

## Import

1. In n8n: Workflows, then Import from File, and pick the JSON.
2. Add your own Gmail credential to the Gmail node, and replace the example addresses. No credential is included.
3. Replace the example addresses and IDs with yours.
4. Test with sample data before you rely on it.

## Data table

Create a data table with these columns: name, email, service, date (text, YYYY-MM-DD), time (text), reminded (boolean). Put its ID in every data table node.

The date uses your instance time zone.
