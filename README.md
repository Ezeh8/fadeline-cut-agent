# Fadeline Cut Agent

A booking agent for Fadeline Cut, a fictional barbershop with 5 services and 2 chairs. Built on Agentplace, with the setup, tests and launch checklist documented in a handover doc.

## Links

- **Live agent:** https://698bdy0fkqwm.run.agentplace.io
- **Handover doc:** [Fadeline-Cut-Agent-Handover-Doc.md](Fadeline-Cut-Agent-Handover-Doc.md)

## What the agent does

Customers book a cut, pay with a demo card, and get a confirmation email. When the agent cannot help, it passes the request to the front desk. Every request is logged.

Behind the chat page: a Google Sheet, two Google Calendars (one per chair), a Google Apps Script and Gmail.

## What is in the handover doc

1. **Build the agent:** how it is set up and how a booking moves from request to confirmation
2. **Launch checklist:** production-readiness questions, staff instructions and the production path
3. **Test it:** every test case with its result
4. **Lost requests:** four checks that catch a booking that went missing
