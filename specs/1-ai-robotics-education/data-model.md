# Data Model: AI & Robotics Educational Book for Decision-Makers

## Content Entities

### Book Content Structure

**Entity**: BookChapter
- **Fields**:
  - title: string (chapter title)
  - content: string (chapter content in Markdown format)
  - wordCount: integer (word count for the chapter)
  - citations: array of Citation (references used in this chapter)
  - keyPoints: array of string (main takeaways from the chapter)
  - targetAudience: array of string (specific audience segments this chapter addresses)

**Validation Rules**:
- wordCount must be between 500-1000 words per chapter (to meet 3,000-5,000 total requirement)
- citations array must contain at least 2 peer-reviewed sources per chapter
- keyPoints must contain 3-5 points per chapter

### Citation and Reference Management

**Entity**: Citation
- **Fields**:
  - id: string (unique identifier for the citation)
  - authors: array of string (authors of the source)
  - title: string (title of the source)
  - journal: string (journal or publication name)
  - year: integer (publication year)
  - doi: string (Digital Object Identifier, if available)
  - url: string (URL to the source)
  - summary: string (brief summary of the source's relevance)
  - evidenceType: string (type of evidence: quantitative, qualitative, case study)

**Validation Rules**:
- year must be within the last 10 years (≥ 2015)
- journal must be peer-reviewed
- evidenceType must be one of: "quantitative", "qualitative", "case study"
- All citations must be in APA (7th edition) format

### AI Application Profile

**Entity**: AIApplication
- **Fields**:
  - name: string (name of the AI application)
  - description: string (brief description)
  - useCases: array of string (specific use cases in educational settings)
  - workloadReduction: string (how it reduces teacher workload)
  - outcomeImprovement: string (how it improves student outcomes)
  - roiFactors: array of string (factors affecting ROI)
  - evidence: array of Citation (supporting evidence)
  - implementationComplexity: string (low/medium/high complexity)

**Validation Rules**:
- Each application must have at least 2 supporting citations
- workloadReduction and outcomeImprovement must be supported by quantitative evidence
- implementationComplexity must be one of: "low", "medium", "high"

### ROI Analysis Framework

**Entity**: ROIAnalysis
- **Fields**:
  - applicationName: string (name of the AI application being analyzed)
  - costFactors: array of object (initial costs, ongoing costs, training costs)
  - benefitFactors: array of object (time savings, improved outcomes, efficiency gains)
  - timeframe: string (time period for ROI calculation)
  - calculationMethod: string (method used for calculation)
  - roiPercentage: number (calculated ROI percentage)
  - paybackPeriod: number (time to recoup investment in months)

**Validation Rules**:
- roiPercentage must be a number between -100 and 1000
- paybackPeriod must be a positive number
- All calculations must be based on evidence from peer-reviewed sources

### Target Audience Profile

**Entity**: AudienceProfile
- **Fields**:
  - role: string (administrator, policymaker, institutional leader)
  - informationNeeds: array of string (specific information needs for this role)
  - decisionFactors: array of string (factors that influence decision-making)
  - painPoints: array of string (challenges this audience faces)
  - roiFocus: string (specific ROI considerations for this role)

**Validation Rules**:
- role must be one of: "administrator", "policymaker", "institutional leader"
- Each profile must have 3-5 information needs and decision factors

## Relationships

- BookChapter contains many Citation (1 to many)
- BookChapter covers many AIApplication (1 to many)
- AIApplication has many Citation (1 to many)
- ROIAnalysis applies to one AIApplication (many to 1)
- AudienceProfile receives targeted BookChapter content (many to many through targeting)

## State Transitions

**Content Development States**:
- DRAFT → REVIEW → APPROVED → PUBLISHED

**Validation Requirements**:
- DRAFT: Basic content written with placeholder citations
- REVIEW: Content reviewed, citations verified, peer-reviewed sources confirmed
- APPROVED: All requirements met, ready for publication
- PUBLISHED: Final content delivered in Markdown format