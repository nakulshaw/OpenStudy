
# Contribution Guidelines

Thank you for your interest in contributing to OpenStudy!

OpenStudy is a community-driven initiative that aims to make educational resources freely accessible to students and self-learners.

Anyone can contribute useful learning materials. You don't need to be a developer to contribute. If you have useful notes or educational resources, you're welcome to share them.

## 1. What Can You Contribute?

We welcome the following resources:

- Handwritten notes (scanned PDFs or images).
- Digitally handwritten notes.
- Typed study notes (PDF, Markdown, DOCX).
- Lecture materials and summaries.
- Programming tutorials and technical documentation.
- Subject-wise revision materials.
- Useful educational resources.

## 2. Repository Structure

OpenStudy organizes learning resources into two primary categories:

```text
OpenStudy/
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── academic/
│   └── Software_Engineering.pdf
│
├── technical/
│
├── contribution.md
└── README.md
```

### Academic

This category contains educational materials related to academic subjects, university courses, and academic learning.

Examples:

- Operating Systems
- Database Management Systems
- Software Engineering
- Computer Networks
- Mathematics
- Digital Electronics
- Data Structures and Algorithms

### Technical

This category contains resources related to programming, software development, and emerging technologies.

Examples:

- Programming Languages
- Web Development
- Artificial Intelligence
- Machine Learning
- Cloud Computing
- DevOps
- System Design
- Frameworks and Libraries

### Organization Rules

1. Place resources in the appropriate category.
2. Create subject or technology-specific folders to organize materials.
3. Use meaningful folder and file names.
4. Avoid duplicate folders and unnecessary nesting.
5. Keep related learning materials together.
6. If a relevant folder doesn't exist, you may create one.

## 3. Guidelines for Submitting Notes

### Handwritten Notes

We accept scanned handwritten notes in PDF or image format.

Please ensure:

- Handwriting is readable.
- Pages are properly aligned and ordered.
- Images are clear and not excessively blurry.
- Unnecessary blank pages are removed.
- The PDF opens correctly before submission.

### Digitally Handwritten Notes

Notes created using tablets or digital handwriting applications are welcome.

PDF is the preferred submission format.

### Typed Notes

Typed notes can be submitted in:

- PDF
- Markdown (.md)
- DOCX

Use appropriate headings, formatting, and organization to make the content easy to understand.

### AI-Converted Notes

Contributors may use OCR or AI tools to convert scanned handwritten notes into digital documents.

However:

- Review the extracted content manually.
- Correct spelling and recognition errors.
- Verify technical terminology, formulas, and equations.
- Preserve the original meaning and context.
- Clearly mention if the document has been AI-transcribed or reformatted.
- Include the original scanned version whenever possible.

AI-converted notes must be reviewed before submission.

## 4. PDF Guidelines

To maintain accessibility and usability:

- Prefer optimized PDFs.
- Maintain readable text and handwriting.
- Avoid unnecessarily large files.
- Use searchable PDFs whenever possible.
- Do not upload password-protected documents.
- Verify that PDFs open correctly before submitting.

As a guideline, try to keep individual PDF files below 10 MB. Larger files may still be accepted when necessary.

## 5. Copyright and Ownership

Please respect intellectual property rights.

- Only submit materials you created or have permission to share.
- Do not upload pirated textbooks or copyrighted paid course materials.
- Do not submit another person's notes without their permission.
- Give appropriate credit to external references.
- Remove personal information such as phone numbers, email addresses, and student IDs.

By submitting a contribution, you confirm that you have the necessary rights to share the material.

## 6. How to Contribute

### Step 1: Fork the Repository

Fork the OpenStudy repository to your GitHub account.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR-USERNAME/OpenStudy.git
```

### Step 3: Create a Branch

Create a separate branch for your contribution.

```bash
git checkout -b add/subject-topic-notes
```

### Step 4: Add Your Resources

Place your materials inside the appropriate category and subject folder.

If the required folder doesn't exist, create it.

### Step 5: Commit Your Changes

```bash
git add .
git commit -m "Add: Software Engineering notes"
```

Use a meaningful commit message describing your contribution.

### Step 6: Push Your Changes

```bash
git push origin add/subject-topic-notes
```

### Step 7: Create a Pull Request

Open a Pull Request against the main OpenStudy repository.

Include the following information:

- Subject or technology name.
- Topic covered.
- Resource format.
- Brief description of the contribution.
- Whether the content is original, AI-converted, or reformatted.

## 7. Review Process

Every contribution will go through a review process before being merged.

Maintainers will check:

- Relevance and educational usefulness.
- Readability and quality.
- Correct folder placement.
- Duplicate content.
- Copyright compliance.
- Accuracy of AI-converted materials, where applicable.

A Pull Request may be:

- Approved and merged.
- Returned for corrections.
- Rejected if it violates these guidelines.

Contributors may be asked to make changes before their submissions are accepted.

## 8. What Not to Contribute

Please do not submit:

- Duplicate resources without meaningful improvements.
- Corrupted or unreadable files.
- Copyrighted books or pirated materials.
- Unrelated promotional content.
- Intentionally misleading educational material.
- Password-protected documents.
- Files containing private or sensitive personal information.

## 9. Need Help?

If you have questions or need assistance contributing, open an issue in the repository.

Suggestions, improvements, and feedback are always welcome.

## Our Philosophy

You don't need perfect notes to contribute.

Even a small collection of useful learning materials can help another student understand a difficult topic.

**OpenStudy — Knowledge grows when it's shared.**
