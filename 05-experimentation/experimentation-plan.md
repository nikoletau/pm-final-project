# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B6 - Driver Alert Notifications |
| Persona | A frontline delivery driver who uses RouteLogic to navigate routes, complete stops, and record proof of delivery throughout the working day |
| Expected outcome | Enable frontline delivery drivers to complete their assigned routes efficiently and reliably using RouteLogic as their primary tool, without interruptions or reliance on manual workarounds such as paper manifests and WhatsApp |
| Primary success metric | Percentage of delivery routes completed without manual workarounds - This measures the percentage of drivers who complete their assigned routes using RouteLogic without relying on paper manifests, WhatsApp messages, or manual recovery of lost route data. An increase in this metric would indicate improved platform reliability, greater user trust, and reduced operational friction |
| Baseline rate | 69% workflow abandonment after Route Assignment |
| Guardrail metric | Delivery Completion Rate - The percentage of assigned deliveries successfully completed must not decrease while improving RouteLogic's reliability. This ensures that changes to the core dispatch experience do not negatively affect drivers' ability to complete their daily deliveries or disrupt existing customer workflows |
| Guardrail boundary | Delivery Completion Rate must not decrease compared to the pre-pilot baseline |
| Second guardrail | Critical route alerts must remain accurate and relevant, avoiding false, duplicate or unnecessary notifications that could distract drivers during deliveries. |
| Minimum Detectable Effect | +20% relative improvement |
| Sample size per arm | 64 |
| Traffic split | 50/50 |
| Test duration | 4 weeks |
| Significance threshold | 95% |

## Control vs. Variant
- **Control (A):** Drivers use the current RouteLogic experience without the new Driver Alert Notifications. They rely on existing in-app information, manual checks, and communication with dispatchers via WhatsApp or phone calls to stay informed about route updates and disruptions.
- **Variant (B):** Drivers receive the new Driver Alert Notifications within RouteLogic, providing timely, relevant and actionable alerts about critical route updates and disruptions, without needing to manually check for changes or contact dispatchers.
- **Held constant (isolation check):** Both groups use the same RouteLogic app, interface, navigation, route data, dispatch workflows, and core features. Driver roles, delivery assignments, operational processes, and access to existing support channels (WhatsApp and phone calls) remain unchanged. The only difference is the presence of Driver Alert Notifications in Variant B.

## Hypothesis
> I believe that B6 - Driver Alert Notifications for A frontline delivery driver who uses RouteLogic to navigate routes, complete stops, and record proof of delivery throughout the working day will result in Enable frontline delivery drivers to complete their assigned routes efficiently and reliably using RouteLogic as their primary tool, without interruptions or reliance on manual workarounds such as paper manifests and WhatsApp, as measured by a +20% relative improvement change in Percentage of delivery routes completed without manual workarounds - This measures the percentage of drivers who complete their assigned routes using RouteLogic without relying on paper manifests, WhatsApp messages, or manual recovery of lost route data. An increase in this metric would indicate improved platform reliability, greater user trust, and reduced operational friction within 4 weeks. We will protect Delivery Completion Rate - The percentage of assigned deliveries successfully completed must not decrease while improving RouteLogic's reliability. This ensures that changes to the core dispatch experience do not negatively affect drivers' ability to complete their daily deliveries or disrupt existing customer workflows throughout the test.

## Shipping criteria
> We will **ship** if Percentage of delivery routes completed without manual workarounds - This measures the percentage of drivers who complete their assigned routes using RouteLogic without relying on paper manifests, WhatsApp messages, or manual recovery of lost route data. An increase in this metric would indicate improved platform reliability, greater user trust, and reduced operational friction improves by ≥ +20% relative improvement at 95% and Delivery Completion Rate - The percentage of assigned deliveries successfully completed must not decrease while improving RouteLogic's reliability. This ensures that changes to the core dispatch experience do not negatively affect drivers' ability to complete their daily deliveries or disrupt existing customer workflows does not reach Delivery Completion Rate must not decrease compared to the pre-pilot baseline after 4 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 4 weeks, no results reviewed before this date.
