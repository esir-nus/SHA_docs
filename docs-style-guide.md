# AI Smart Home Assistant - Documentation Writing Standards

## 📋 **Overview**

This document standard aims to ensure consistency, readability, and practicality of all documentation for the AI Smart Home Assistant project. Based on the ROS2 architecture for smart home terminal projects, documentation is divided into three main categories:

- **Development Documentation** (`developer documentation/`) - Technical implementation, APIs, architecture design
- **User Documentation** (`user documentation/`) - User manuals, tutorials, troubleshooting
- **Management Documentation** (`management documentation/`) - Product requirements, project plans, process standards

## 🎯 **Core Principles**

### **1. Easy to Browse Quickly**
- Use clear section headings as signposts
- Include table of contents to help readers quickly locate information
- Keep paragraphs short, with important information in separate paragraphs
- Use topic sentences at the beginning of paragraphs to provide independent previews
- Place topic words at the beginning of topic sentences
- Place key points at the beginning of documents and sections
- Use bullet points and tables
- Use bold text to highlight important content

### **2. Writing Quality**
- Keep sentences concise, break up long sentences
- Avoid ambiguous expressions
- Avoid left-branching sentence structures
- Avoid using demonstrative pronouns across sentences
- Maintain consistency in terminology and formatting
- Don't assume reader thoughts or states

### **3. Broad Applicability**
- Explain complex concepts in simple language
- Avoid abbreviations, write out complete terms
- Actively provide problem solutions
- Use specific and accurate terminology
- Keep code examples generic and exportable
- Prioritize topics by value
- Don't teach bad habits

## 📁 **Document Structure Standards**

### **Document Classification**

#### **Development Documentation** (`developer documentation/`)
- **API Documentation**: How to use functions, classes, interfaces
- **Code Documentation**: Code comments and logic explanations
- **System Architecture Documentation**: Overall architecture, module division, data flow
- **Design Documentation**: Feature module design plans and implementation details
- **Release Notes**: Version updates, new features, bug fixes

#### **User Documentation** (`user documentation/`)
- **User Manuals**: Product features, operation steps, best practices
- **Tutorials**: Step-by-step guidance to complete specific tasks
- **Frequently Asked Questions**: FAQ answers
- **Troubleshooting**: Problem diagnosis and solutions
- **Knowledge Base**: Comprehensive user guides

#### **Management Documentation** (`management documentation/`)
- **Project Plans**: Timelines, resource allocation, milestones
- **Product Requirements Documents**: Feature requirements, user stories, acceptance criteria
- **Roadmaps**: Product development direction and timeline planning
- **Meeting Records**: Important decisions and action items
- **Process Documentation**: Team workflows and standards

### **File Naming Standards**

```
[category]-[module]-[type]-[version].md

Examples:
dev-orchestrator-api-v1.0.md
user-quickstart-guide-v1.0.md
mgmt-product-roadmap-v1.0.md
```

### **Document Templates**

#### **Technical Document Template**
```markdown
# [Document Title]

## 📋 **Overview**
[Brief description of document purpose and content]

## 🎯 **Target Audience**
[Clearly define target audience groups]

## 📚 **Table of Contents**
- [Section 1](#section1)
- [Section 2](#section2)
- [Section 3](#section3)

## 📖 **Detailed Content**

### [Section 1]
[Content...]

### [Section 2]
[Content...]

## 🔗 **Related Documents**
- [Related Document 1](link)
- [Related Document 2](link)

## 📝 **Update Records**
| Version | Date | Update Content | Author |
|---------|------|----------------|--------|
| 1.0 | 2024-01-01 | Initial version | [Author] |
```

## 🎨 **Formatting Standards**

### **Heading Hierarchy**
- **Level 1 Heading**: `# Heading` - Document main title
- **Level 2 Heading**: `## Heading` - Main sections
- **Level 3 Heading**: `### Heading` - Subsections
- **Level 4 Heading**: `#### Heading` - Sub-sections

### **Emphasis and Highlighting**
- **Important Information**: `**bold text**`
- **Code**: `` `code snippet` ``
- **File Path**: `path/to/file`
- **Command**: `command --option`

### **List Format**
```markdown
- Unordered list item
- Another list item

1. Ordered list item
2. Another list item
```

### **Code Blocks**
```markdown
```python
# Python code example
def example_function():
    return "Hello World"
```

```bash
# Command line example
ros2 launch robot_ai_assistant orchestrator.launch.py
```
```

### **Table Format**
```markdown
| Column Title 1 | Column Title 2 | Column Title 3 |
|----------------|----------------|----------------|
| Data 1         | Data 2         | Data 3         |
| Data 4         | Data 5         | Data 6         |
```

### **Links and References**
```markdown
[Link Text](URL)
[Internal Document Link](../path/to/file.md)
```

## 🔧 **Technical Document Special Standards**

### **API Document Format**
```markdown
## 🔧 **API Name**

### **Function Description**
[API purpose and functionality]

### **Parameters**
| Parameter Name | Type | Required | Description |
|----------------|------|----------|-------------|
| param1 | string | Yes | Parameter description |

### **Return Values**
| Field | Type | Description |
|-------|------|-------------|
| result | object | Return result |

### **Example**
```python
# Usage example
response = api_function(param1="value")
```

### **Error Codes**
| Error Code | Description | Solution |
|------------|-------------|----------|
| 1001 | Parameter error | Check parameter format |
```

### **Architecture Diagram Standards**
Use Mermaid syntax to draw architecture diagrams:

```markdown
```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[👤 Voice Input]
        TI[👆 Touch Interface]
    end
    
    subgraph "Coordination Layer"
        O[🧠 Smart Home Orchestrator]
        BT[🌳 py_trees Behavior Tree]
    end
    
    UI --> O
    TI --> O
    O --> BT
```
```

### **Configuration Examples**
```yaml
# Configuration example
orchestrator:
  behavior_tree_type: "robust_interaction"
  interaction_timeout: 30.0
  max_errors: 5
```

## 🌐 **Multi-language Support**

### **Chinese Document Standards**
- Use simplified Chinese
- Keep technical terms in English original
- Use Chinese for code comments
- Maintain consistency in professional terminology

### **English Document Standards**
- Use standard American English
- Use industry-standard technical terms
- Use English for code comments
- Maintain terminology consistency

## 📊 **Version Control**

### **Document Version Numbers**
- **Major Version**: Major updates or architectural changes
- **Minor Version**: Feature additions or important modifications
- **Revision Number**: Error corrections or minor changes

### **Update Record Format**
```markdown
## 📝 **Update Records**

| Version | Date | Update Content | Author | Reviewer |
|---------|------|----------------|--------|----------|
| 1.0.0 | 2024-01-01 | Initial version | [Author] | [Reviewer] |
| 1.1.0 | 2024-01-15 | Added API documentation | [Author] | [Reviewer] |
| 1.1.1 | 2024-01-20 | Fixed errors | [Author] | [Reviewer] |
```

## 🔍 **Quality Checklist**

### **Content Check**
- [ ] Document objectives are clear
- [ ] Target audience is clear
- [ ] Content is complete and accurate
- [ ] Examples are practical and effective
- [ ] Links are valid
- [ ] Update records are complete

### **Format Check**
- [ ] Heading hierarchy is correct
- [ ] Format standards are consistent
- [ ] Code examples are runnable
- [ ] Table format is correct
- [ ] Images are clear and usable

### **Readability Check**
- [ ] Language is concise and clear
- [ ] Terminology usage is consistent
- [ ] Logical structure is clear
- [ ] Easy to browse quickly
- [ ] Error messages are clear

## 🛠️ **Tools and Templates**

### **Recommended Tools**
- **Markdown Editor**: VS Code, Typora
- **Chart Tools**: Mermaid, Draw.io
- **Version Control**: Git
- **Collaboration Platform**: GitHub, GitLab

### **Template Files**
- `templates/tech-doc-template.md` - Technical document template
- `templates/user-guide-template.md` - User document template
- `templates/api-doc-template.md` - API document template

## 📚 **Reference Resources**

### **Project Related**
- [ROS2 Documentation Standards](https://docs.ros.org/)
- [Python Documentation Standards](https://www.python.org/dev/peps/pep-0257/)
- [Markdown Syntax Guide](https://www.markdownguide.org/)

### **Industry Standards**
- [Google Documentation Standards](https://developers.google.com/style)
- [Microsoft Documentation Standards](https://docs.microsoft.com/style-guide/)
- [GitHub Documentation Best Practices](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)

## 🤝 **Contribution Guidelines**

### **Submit New Documents**
1. Create document using appropriate template
2. Follow format standards
3. Complete quality checklist
4. Submit Pull Request
5. Wait for review and merge

### **Update Existing Documents**
1. Create feature branch
2. Update document content
3. Update version records
4. Submit Pull Request
5. Wait for review and merge

### **Review Standards**
- Content accuracy and completeness
- Format standard consistency
- Readability and practicality
- Link validity
- Example runnability

---

**Last Updated**: January 2024
**Version**: 1.0.0
**Maintainer**: AI Smart Home Assistant Development Team
