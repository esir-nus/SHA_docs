# 📁 AI Smart Home Assistant - Directory Structure

## 🎯 **Project Overview**
This document provides a comprehensive overview of the AI Smart Home Assistant documentation system structure.

## 📂 **Root Directory Structure**

```
AI Smart Home Assistant/
├── 📄 README.md                           # Main project documentation
├── 📄 docs-style-guide.md                 # Documentation writing standards
├── 📄 dev-sop-checklist.md                # Development SOP checklist
├── 📄 DIRECTORY_STRUCTURE.md              # This file - directory structure guide
├── 📄 directory-structure.txt             # Auto-generated tree structure
│
├── 📁 developer documentation/            # Technical implementation documents
│   ├── 📄 readme.txt                      # Developer documentation description
│   └── 📄 placeholder.py                  # Placeholder file
│
├── 📁 user documentation/                 # User usage documents
│   ├── 📄 readme.txt                      # User documentation description
│   └── 📄 placeholder.py                  # Placeholder file
│
├── 📁 management documentation/           # Project management documents
│   ├── 📄 readme.txt                      # Management documentation description
│   ├── 📄 ai-display-prd.md               # Product requirements document
│   └── 📄 placeholder.py                  # Placeholder file
│
├── 📁 templates/                          # Document templates
│   ├── 📄 tech-doc-template.md            # Technical document template
│   ├── 📄 user-guide-template.md          # User guide template
│   ├── 📄 api-doc-template.md             # API document template
│   ├── 📄 api-doc-template.md.backup      # Backup of API template
│   └── 📄 placeholder.py                  # Placeholder file
│
└── 📁 archived/                           # Archived documents
    ├── 📄 AI智能管家.pdf                   # Archived AI assistant document
    ├── 📄 AI智能管家R.pdf                  # Archived AI assistant R document
    ├── 📄 AI智能管家完全R.pdf              # Archived AI assistant complete R document
    └── 📄 placeholder.py                  # Placeholder file
```

## 📋 **Documentation Categories**

### **🔧 Developer Documentation** (`developer documentation/`)
Technical documents for developers, including:
- **API Documentation**: Function, class, and interface usage methods
- **Code Documentation**: Code comments and logic explanations
- **System Architecture Documentation**: Overall architecture, module division, data flow
- **Design Documents**: Functional module design plans and implementation details
- **Release Notes**: Version updates, new features, bug fixes

### **👥 User Documentation** (`user documentation/`)
Usage documents for end users, including:
- **User Manual**: Product features, operation steps, best practices
- **Tutorials**: Step-by-step guidance to complete specific tasks
- **FAQ**: Frequently asked questions and answers
- **Troubleshooting**: Problem diagnosis and solutions
- **Knowledge Base**: Comprehensive user guide

### **📊 Management Documentation** (`management documentation/`)
Documents for project management, including:
- **Project Plans**: Timelines, resource allocation, milestones
- **Product Requirements Documents**: Functional requirements, user stories, acceptance criteria
- **Roadmaps**: Product development direction and timeline planning
- **Meeting Notes**: Important decisions and action items
- **Process Documentation**: Team workflow and standards

### **📝 Templates** (`templates/`)
Document templates for consistent formatting:
- **Technical Document Template**: For developer documentation
- **User Guide Template**: For user documentation
- **API Document Template**: For API documentation
- **Backup Files**: Template backups for version control

### **📦 Archived** (`archived/`)
Historical and deprecated documents:
- **PDF Documents**: Previous versions of documentation
- **Legacy Files**: Outdated but preserved for reference

## 🏗️ **System Architecture Integration**

This documentation system is designed to integrate with the ROS2-based AI Smart Home Assistant system:

### **Core Components Alignment**
- **🧠 Smart Home Orchestrator**: Documented in developer documentation
- **🔄 Workflow Layer**: Workflow documentation in developer section
- **🔧 Tool Layer**: Tool-specific documentation in developer section
- **📱 User Interface**: User documentation for interface usage

### **Technology Stack Documentation**
- **Framework**: ROS2 Humble documentation
- **Behavior Tree**: py_trees documentation
- **AI Models**: Model integration documentation
- **Speech Processing**: Audio tool documentation
- **TTS**: Text-to-speech documentation
- **Hardware**: Hardware integration guides

## 📝 **File Naming Conventions**

### **Document Categories**
```
[category]-[module]-[type]-[version].md

Examples:
- dev-orchestrator-api-v1.0.md
- user-quickstart-guide-v1.0.md
- mgmt-product-roadmap-v1.0.md
```

### **Template Files**
```
[type]-doc-template.md

Examples:
- tech-doc-template.md
- user-guide-template.md
- api-doc-template.md
```

## 🔄 **Version Control Structure**

### **Git Repository Organization**
```
SHA_docs/
├── 📄 README.md                           # Repository overview
├── 📄 docs-style-guide.md                 # Documentation standards
├── 📄 dev-sop-checklist.md                # Development checklist
├── 📄 DIRECTORY_STRUCTURE.md              # This structure guide
├── 📄 directory-structure.txt             # Auto-generated tree
│
├── 📁 developer documentation/            # Technical docs
├── 📁 user documentation/                 # User guides
├── 📁 management documentation/           # Project management
├── 📁 templates/                          # Document templates
└── 📁 archived/                           # Historical documents
```

## 🚀 **Quick Navigation Guide**

### **For Developers**
1. Start with `developer documentation/readme.txt`
2. Review `docs-style-guide.md` for standards
3. Use `templates/tech-doc-template.md` for new docs

### **For Users**
1. Begin with `user documentation/readme.txt`
2. Check `user documentation/` for guides
3. Use `templates/user-guide-template.md` for new guides

### **For Project Managers**
1. Review `management documentation/readme.txt`
2. Check `management documentation/ai-display-prd.md`
3. Use templates for new management docs

## 📊 **Documentation Statistics**

- **Total Directories**: 5 main categories
- **Template Files**: 4 document templates
- **Archived Documents**: 3 PDF files
- **Placeholder Files**: 6 placeholder files
- **Main Documentation**: 4 core documents

## 🔍 **Maintenance Notes**

### **Regular Updates**
- Update `directory-structure.txt` after structural changes
- Maintain `DIRECTORY_STRUCTURE.md` for human readability
- Keep templates synchronized with style guide
- Archive outdated documents in `archived/` folder

### **Quality Assurance**
- Follow `docs-style-guide.md` standards
- Use appropriate templates for new documents
- Maintain consistent naming conventions
- Regular review of archived documents

---

**Last Updated**: January 2024  
**Documentation System Version**: 1.0.0  
**Maintenance Team**: AI Smart Home Assistant Development Team 