# Medical & Pharmaceutical Content Intelligence Platform

An AI-driven solution for analyzing, validating and improving medical and pharmaceutical documents through intelligent agent collaboration and Generative AI.

## Overview

Medical and pharmaceutical organizations work with large volumes of technical documents containing clinical information, product claims, scientific references and regulatory content. Reviewing these materials manually can be time-consuming and requires careful verification of the information presented.

This project explores an automated approach to medical content assessment using specialized AI agents and large language models.

Users can submit medical or pharmaceutical documents for analysis. The application processes the content at page level, identifies relevant statements and evaluates them against available reference materials and external scientific information sources.

The system then consolidates its findings into a structured review report, highlighting potential concerns, assigning severity levels and suggesting improvements.

## Core Capabilities

### 1. Intelligent Document Processing
- Accept medical and pharmaceutical documents in PDF format.
- Extract and process document content page by page.
- Identify important statements, claims and supporting information.
- Maintain references to the relevant document pages.

### 2. Collaborative AI Review
- Use multiple specialized AI agents to examine different aspects of submitted content.
- Coordinate review activities through an agent-based architecture.
- Combine findings from different review stages into a consolidated assessment.

### 3. Scientific Claim Validation
- Examine medical and pharmaceutical claims against available reference documents.
- Identify statements that may lack sufficient supporting evidence.
- Compare claims with information retrieved from external scientific resources.

### 4. External Knowledge Integration
- Retrieve relevant scientific information from PubMed.
- Access drug-related information through OpenFDA.
- Search clinical research information through ClinicalTrials.gov.
- Use external evidence to support the document assessment.

### 5. Issue Classification and Assessment
- Identify potential inconsistencies and unsupported statements.
- Categorize findings according to their nature.
- Assign severity levels to help reviewers prioritize issues.
- Provide explanations and supporting references for identified concerns.

### 6. Automated Review Reporting
- Generate consolidated document assessment reports.
- Present identified issues with their corresponding evidence.
- Include severity assessments and suggested corrections.
- Help reviewers understand which sections may require further attention.

## System Architecture

The application follows a multi-agent architecture in which different AI components collaborate to perform document analysis and validation.

The overall processing flow is:

1. A user submits a medical or pharmaceutical document.
2. The document processing component extracts its contents.
3. Specialized AI agents examine the extracted information.
4. Relevant claims are checked against reference materials.
5. External information sources are queried for additional evidence.
6. Review findings are consolidated and evaluated.
7. A structured assessment report is generated for human review.

## Technology Stack

| Component | Technologies |
|---|---|
| Generative AI | Amazon Bedrock |
| Agent Runtime | Amazon Bedrock AgentCore |
| Agent Development | Strands Agents SDK |
| Agent Communication | Model Context Protocol (MCP) |
| Backend | Python |
| Frontend | React, TypeScript, Vite |
| UI | Tailwind CSS, shadcn/ui |
| Cloud Infrastructure | AWS CDK |
| Authentication | Amazon Cognito |
| Document Storage | Amazon S3 |
| External Knowledge | PubMed, OpenFDA, ClinicalTrials.gov |
| Containerization | Docker |

## Application Use Cases

- Medical content quality assessment.
- Pharmaceutical product claim verification.
- Scientific evidence validation.
- Identification of potentially misleading or unsupported medical statements.
- Medical document review assistance.
- Pharmaceutical marketing material assessment.

## Business Value

The platform demonstrates how AI-based automation can support medical and pharmaceutical content review processes.

By combining document understanding, scientific information retrieval and multi-agent reasoning, it aims to:

- Reduce repetitive manual review activities.
- Improve the consistency of document assessments.
- Make supporting evidence easier to trace.
- Help reviewers identify potentially problematic content.
- Accelerate the preparation of review reports.

## Responsible AI and Human Review

The platform is intended to assist qualified medical, legal and regulatory reviewers. AI-generated findings should be independently verified before being used for compliance or publication decisions.

The system does not replace professional medical judgment or formal regulatory approval.

## Project Background

This repository is based on the AWS Samples Medical Content Review Agent reference implementation. The implementation and architecture are being studied and extended to develop a customized medical and pharmaceutical content review application.

**Original reference:** https://github.com/aws-samples/sample-medical-content-review-agent

Applicable original license terms and attribution notices are retained.

## Future Enhancements

- Additional specialized agents for different review categories.
- Improved evidence retrieval and ranking.
- Custom review rules and configurable severity assessment.
- Enhanced reporting and review history.
- Integration with additional pharmaceutical reference databases.
- Expanded automated testing and evaluation of AI-generated findings.