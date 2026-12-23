# PuheLasku – Voice-to-Invoice & AI Work Estimator

Building AI course project

## Summary

PuheLasku is an AI-powered invoicing and quoting web application built for tradespeople and contractors. Users dictate job details on-site, and AI automatically structures line items, estimates work hours and materials by complexity, and generates ready-to-send quotes and invoices.

## Background

* Independent contractors and tradespeople spend hours on paperwork and invoicing after physically demanding workdays.
* Underpricing complex jobs is a common problem when estimating hours and materials manually under time pressure.
* Having built [PuheLasku](https://puhelasku.fi), my goal is to eliminate evening admin work and help entrepreneurs price jobs accurately directly from the job site.

## How is it used?

A contractor speaks into their phone on-site (e.g., describing installation hours, hourly rate, materials, and VAT). The system transcribes the audio, extracts structured invoice rows, or breaks down a vague job description into clear work phases (demolition, installation, finishing) with a difficulty multiplier (-10% to +40%). The customer approves the quote via a link, which converts into a Finvoice 3.0 / online payment invoice in one click.

## Data sources and AI methods

* **Data:** Real-time user voice dictations (deleted immediately after processing for GDPR compliance), Finnish YTJ company registry lookups, and domain-specific pricing/VAT rules (25.5%, 13.5%, 10%, 0%).
* **AI methods:** Automatic Speech Recognition (ASR) for Finnish voice transcription, combined with Large Language Models (LLMs) and structured JSON output extraction to parse unstructured speech into validated invoice rows and multi-phase work estimates.
* **Quality Assurance:** End-to-end automated testing with Playwright (`puhelasku-playwright-tests`) to verify UI flows and calculation accuracy.

## Challenges

* Background noise on construction sites can reduce speech-to-text accuracy, requiring an easy manual review and edit step before sending.
* AI work-hour estimates are directional guides—final responsibility for pricing and material quantities always remains with the contractor.
* Strict privacy requirements mean audio files must never be stored or used for model training.

## What next?

* Learn from each contractor's own historical quotes and realized hours to personalize future work-time estimates.
* Expand automated accounting integrations and predictive cash-flow insights for small businesses.

## Acknowledgments

* Developed as part of the [PuheLasku](https://puhelasku.fi) service and submitted as a final project for the [Building AI](https://elementsofai.com) course by the University of Helsinki and Reaktor.
