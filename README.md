# Customer Order Flow Diagram

A comprehensive flowchart mapping the complete customer journey from order placement to completion, including all email touchpoints and decision branches.

## Overview

This Mermaid diagram visualizes the end-to-end customer order process, tracking every stage from initial purchase through delivery, returns, and customer service interactions. It's designed to help teams understand the complete customer experience and identify all automated email touchpoints in the order lifecycle.

## What This Diagram Covers

### Order Processing Flow
- New vs. returning customer handling
- Payment processing and error handling
- Order confirmation and processing notifications
- Order editing and cancellation workflows

### Fulfillment & Shipping
- Order fulfillment and shipping confirmations
- Tracking updates and delivery notifications
- Delayed fulfillment handling
- Missed delivery scenarios and retry logic

### Post-Delivery Experience
- Customer satisfaction surveys (NPS)
- Return request processing
- Return approval/decline workflows
- Refund processing

### Email Automation Points
The diagram identifies **15+ automated email touchpoints** including:
- Welcome emails for new customers
- Order confirmations and updates
- Shipping and tracking notifications
- Return and refund confirmations
- Customer satisfaction surveys

## Usage

### Viewing the Diagram
The flowchart is created using [Mermaid](https://mermaid.js.org/) syntax and can be viewed in:
- GitHub (native Mermaid support)
- Mermaid Live Editor
- Any Mermaid-compatible markdown viewer
- Documentation platforms that support Mermaid

### Integration Ideas
This diagram can be used for:
- **Customer Service Training** - Understanding all possible customer journey paths
- **Email Marketing Setup** - Identifying automation triggers and sequences
- **Process Documentation** - Onboarding new team members
- **System Integration Planning** - Mapping touchpoints between systems
- **Customer Experience Optimization** - Identifying improvement opportunities

## Technical Details

- **Format**: Mermaid Flowchart
- **Direction**: Top-Down (TD)
- **HTML Labels**: Enabled for enhanced formatting
- **Decision Points**: 12 major decision nodes
- **End States**: Single unified end flow

## Contributing

When updating this diagram:
1. Maintain the logical flow from top to bottom
2. Ensure all decision branches have clear Yes/No paths
3. Keep email naming consistent with your platform (currently shows "Klavyio")
4. Test the Mermaid syntax before committing

## File Structure

```
.
├── README.md           # This file
└── order-flow.mmd      # Mermaid diagram source
```
