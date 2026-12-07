## Estimate vs Invoices

The primary estimate (`set_primary_project_estimate`) is the plan the project is settled against.
`get_project_settlement` (scope `settlements.read`, project visible to the person) is the application's
"Finanse" (project money) page, in the saved project currency (PLN when absent):

- `state`: SETUP, PLANNED, IN_PROGRESS or CLOSED — the backend decides which answers make sense;
- `profit`: planned profit, expected profit (job value minus the higher of planned cost and spent),
  and profit to date (`invoicedNet`, net sales minus the full cost). `status` is ON_PLAN, NEAR_LIMIT,
  OVER_PLAN or NO_DATA. A null value means data is unavailable.
- `client` (gross): job value, invoiced, received, owed, overdue, `toInvoiceNowGross` (due instalments and
  finished work) and `notInvoicedYetGross` (rest of the job) — two different amounts;
- `costs`: planned cost, spent and `sources` INVOICES, LABOR and EXPENSES. Labor covers logged hours
  with pay rates, including entries without a schedule stage. Use subcontractor invoices for their cost.
  An expense linked to a project cost invoice is counted once. Only sources with `included: true`
  contribute. Explain gaps such as `hoursWithoutRate` or `unavailableReason: NO_ACCESS` when the
  connection lacks `budget.read`.
- `summary`: primary estimate net/gross and planned direct cost, sales invoiced to the customer with paid,
  outstanding and overdue amounts, purchase costs, net balance, margin, share of the estimate already invoiced
  and share of the planned cost already spent. Invoices in other currencies are only counted, never converted;
- the project customer and `plan` (primary estimate plan versus invoiced actuals: planned and actual income,
  cost and margin, remaining amount to invoice, remaining cost budget, `overBudget`);
- suppliers (`vendors`) grouped by seller tax ID, `monthly` cash flow for the last 12 months and prioritized
  `alerts`, each with `code`, `severity`, optional `amount`/`percent`/`count` and an explanatory `meaning`.

Use it when the user asks how the project is doing, who owes what, which suppliers cost most or what to do
next. Never recompute these figures from estimate rows or invoice lists, or rebuild the chart or alerts. Use
`list_invoices` with `projectId` (and `direction`, `overdueOnly`) for the underlying invoices.

When an included source has `amountIsGross: true`, explain that spent and profit calculations use the
gross amount entered in Budget alongside net costs. For a stage breakdown, use
`get_project_stage_settlement`. Its `expenseCostNet` uses that same recorded amount.

Totals include KSeF invoices and manually recorded invoices assigned to the project. When they look
incomplete, call `list_invoices_to_assign`, show its suggestions and assign the accepted ones with
`assign_invoice`. A project without a customer can get one with `set_project_customer`.

The planned cost is the primary estimate's direct cost (material + labor + equipment from service
compositions and own rows). A service priced by hand without a composition adds to planned income but not to
planned cost, so the planned margin looks higher than it is; say so when such rows exist.
`PLAN_COST_INCOMPLETE` means `count` primary-estimate positions worth `amount` net are priced without a
composition: planned cost is understated and planned margin overstated — tell the user and offer to add
compositions.
