# 📄 AI Resume Analyzer

A React and TypeScript-based resume analysis prototype that demonstrates a user-friendly workflow for uploading a resume and viewing structured career insights.

The application is designed to organize resume-related insights into sections such as personal information, skills, role recommendations, salary estimates, and improvement suggestions.

> **Current implementation:** Resume upload and the analysis dashboard are implemented, but document text extraction and live AI integration are not yet connected. The current analysis uses simulated logic and placeholder input.

## ✨ Key Features

- **Resume Upload Interface:** Supports PDF, DOC, DOCX, and TXT file selection.
- **Drag-and-Drop Upload:** Provides an easy way to select a resume.
- **Personal Information Analysis:** Displays a structured personal information section.
- **Skills Analysis:** Identifies selected technical skills using keyword matching.
- **Role Recommendations:** Suggests possible career roles based on detected keywords.
- **Salary Estimation:** Displays illustrative salary ranges based on simulated logic.
- **Improvement Suggestions:** Organizes suggested technical, professional, and resume improvements.
- **Tabbed Results Dashboard:** Presents analysis sections in a structured interface.

## ⚙️ Application Workflow

1. The user selects or drops a resume file into the upload area.
2. The interface validates the supported file type.
3. The application initiates the analysis workflow.
4. The current prototype passes placeholder text based on the uploaded filename to its analysis utility.
5. The utility generates simulated insights using keyword matching and predefined rules.
6. Results are displayed in separate dashboard sections.

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Language | TypeScript, JavaScript |
| Frontend | React 18 |
| Build Tool | Vite |
| UI Components | shadcn/ui, Radix UI |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Charts | Recharts |

## 🏗️ Project Structure

```text
AI_Resume_Analyzer/
├── src/
│   ├── components/
│   │   └── analyzer/
│   ├── pages/
│   │   └── ResumeAnalyzer.tsx
│   ├── utils/
│   │   └── resumeAnalyzer.ts
│   └── ...
├── public/
├── package.json
├── vite.config.ts
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm

### 1. Clone the repository

```bash
git clone https://github.com/meenakshi2776/AI_Resume_Analyzer.git
cd AI_Resume_Analyzer
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

### 4. Create a production build

```bash
npm run build
```

## 🔮 Future Improvements

- Implement actual PDF, DOC, and DOCX text extraction.
- Integrate an LLM or NLP-based resume analysis service.
- Improve skill extraction and job-role matching.
- Replace simulated salary estimates with reliable, sourced market data.
- Add job-description matching and resume scoring based on transparent criteria.
- Include secure file handling and privacy-focused data processing.

## 👩‍💻 Developer

**Meenakshi Singanamala**

[GitHub](https://github.com/meenakshi2776) · [LinkedIn](https://www.linkedin.com/in/meenakshi-singanamala-610107300/)

---

⭐ If you find this project interesting, consider giving the repository a star!
