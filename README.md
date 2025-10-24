# Municipal Code Enforcement Software

A Clarity smart contract for managing municipal code violations from initial reporting through appeal resolution. Built for cities and towns needing a transparent, auditable system to track building code violations, property maintenance issues, and zoning infractions.

## Overview

Citizens or officials can report violations with property address, type, description, and severity level. The system tracks each violation through its complete lifecycle: reported, inspected, cited, and resolved. Inspections get scheduled with specific inspectors and dates, then marked complete with detailed notes. Citations link to violations and include fine amounts—property owners can pay directly through the contract. If they disagree, they submit appeals with reasoning, which administrators then approve or deny with written decisions.

## Features

- Violation reporting with severity classification
- Inspection scheduling and completion tracking
- Citation issuance with fine processing
- Payment recording with timestamps
- Appeal submission and resolution workflow
- Complete audit trail for all enforcement actions

The contract uses four maps (violations, inspections, citations, appeals) to maintain data integrity while keeping relationships clear through ID references.
