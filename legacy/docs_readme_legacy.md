# ShadowHound Documentation

Welcome to the ShadowHound documentation! This guide helps you navigate the complete documentation structure.

---

## 🚀 Quick Start

New to ShadowHound? Start here:

- **[Quick Start Guide](Quick-Start)** - Get up and running in 15 minutes
- **[Quick Reference](Quick-Reference)** - Command cheat sheet and common tasks
- **[Setup Status](Setup-Status)** - Current configuration and readiness

---

## 📖 Core Documentation

### Project Overview
- [Project Context](Project) - High-level vision and goals
- [Architecture Overview](Readme) - System design and components
- [TODO List](Todo) - Current tasks and priorities
- [Roadmap](Roadmap) - Future plans and milestones

### Hardware
- [Hardware Setup](Readme) - Robot and sensor configuration
- [Network & Power Topologies](Network-Power-Topologies) - Comprehensive wiring and power configurations for all hardware variants

### Software
- [Software Overview](Readme) - Software stack guide
- [ROS2 Setup](Ros2-Setup) - ROS2 installation and configuration
- [DIMOS Quick Start](Dimos-Quick-Start) - DIMOS framework guide
- [Start Script Reference](Start-Script-Reference) - Launch system guide

---

## 🔧 Configuration

### Environment & Backends
- [Environment Variables](Environment-Variables) - All environment settings
- [Embeddings Auto-Detection](Embeddings-Auto-Detection) - Local vs cloud embeddings

### LLM Backends
- [Backend Quick Reference](Backend-Quick-Reference) - Choose your LLM backend
- [Local LLM Integration](Local-Llm-Integration-Summary) - vLLM, Ollama, llama.cpp
- [Ollama Setup](Ollama-Setup) - Ollama configuration
- [vLLM Quickstart](Vllm-Quickstart) - vLLM setup on Thor

---

## 🛠️ Development

### Getting Started
- [Development Guide](Readme) - Contribution guidelines
- [DIMOS Development Policy](Dimos-Development-Policy) - Submodule workflow
- [Copilot CLI Setup](Copilot-Cli-Setup) - AI assistant setup

### Agent System
- [Agent Architecture](Dimos-Agent-Architecture) - Agent design
- [Agent Tasks](Agent-Tasks) - Agent capabilities
- [Agent Refactor Analysis](Agent-Refactor-Analysis) - Recent changes

### Integrations
- [DIMOS Integration](Dimos-Integration) - DIMOS framework integration
- [Vision Integration](Vision-Integration-Design) - VLM and camera setup
- [RAG Integration](Rag-Integration) - Semantic memory
- [ChatGPT Integration](Chatgpt-Integration) - OpenAI API usage

### Web Interface
- [Web Interface Integration](Web-Interface-Integration) - Dashboard setup
- [WebRTC Configuration](Webrtc-Configuration) - Real-time video
- [UI Redesign Summary](Ui-Redesign-Summary) - Current UI state

---

## 🐛 Troubleshooting

### Common Issues
- [Troubleshooting Guide](Readme) - Debug procedures
- [Mission Agent Troubleshooting](Troubleshooting-Mission-Agent) - Agent issues
- [Debugging Robot Commands](Debugging-Robot-Commands) - Robot control issues
- [Topic Diagnostics](Topic-Diagnostics) - ROS2 topic debugging

### Known Issues
- [Command Mode Conflict](Command-Mode-Conflict) - Terminal input issues
- [Issue Tracker](Readme) - Documented bugs and workarounds

---

## 📊 API Reference

### Auto-Generated Documentation
- [API Index](Index) - All package documentation
- [Mission Agent API](Shadowhound-Mission-Agent-Api) - Mission executor
- [Skills API](Shadowhound-Skills-Api) - Robot skills

### ROS2 Packages
- [shadowhound_mission_agent](Shadowhound-Mission-Agent)
- [shadowhound_skills](Shadowhound-Skills)
- [shadowhound_bringup](Shadowhound-Bringup)

---

## 🗺️ Navigation by Topic

### Architecture & Design
- [Architecture](Architecture)
  - System architecture
  - Camera architecture
  - Deployment topology
  - Architecture clarifications

### Deployment
- [Deployment](Deployment)
  - Laptop setup
  - Orchestrated launch
  - Environment strategies
  - Deployment sync

### Development Process
- [Development](Development)
  - Development tracking
  - Branch consolidation
  - Auto-update system
  - Cache clearing guide
  - QOL improvements

### Historical Records
- [History](History)
  - Merge summaries
  - EOD summaries
  - Migration notes

### Research & Experiments
- [Research](Research)
  - Development log
  - Experimental features

### Simulation
- [Simulation](Simulation)
  - Gazebo setup
  - Mock environments

### Networking
- [Networking](Networking)
  - WebRTC direct test
  - Network configuration

---

## 📝 Documentation Standards

### Writing Guidelines
- Use [Obsidian-style wikilinks](Agents) for cross-references
- Include YAML front-matter in all docs:
  ```yaml
  ---
  tags: [category, topic]
  status: active|archived|outdated
  related: []
  summary: >
    Brief description
  ---
  ```
- Follow the [page template](Page)

### Organization
- Keep root directory minimal (< 10 files)
- Group related docs in subdirectories
- Create README.md index for each subdirectory
- Use descriptive, consistent naming (snake_case.md)

### Maintenance
- Archive old docs in `archive/`
- Update links when moving files
- Run link validation: `python tools/validate_wikilinks.py --docs docs`
- Sync to GitHub Wiki: `python tools/wiki_sync.py --push`

---

## 🔗 External Resources

- **GitHub Repository**: [danmartinez78/shadowhound](https://github.com/danmartinez78/shadowhound)
- **GitHub Wiki**: [ShadowHound Wiki](https://github.com/danmartinez78/shadowhound/wiki)
- **MkDocs Site**: [Documentation Site](https://danmartinez78.github.io/shadowhound/) (if deployed)
- **ROS2 Documentation**: [docs.ros.org](https://docs.ros.org/en/humble/)
- **DIMOS Framework**: [DIMOS Repository](https://github.com/dimensionalOS/dimos-unitree)

---

## 📞 Getting Help

1. **Search Documentation**: Use Ctrl+F or GitHub search
2. **Check Troubleshooting**: [troubleshooting/README.md](Readme)
3. **Review Known Issues**: [issues/](Issues)
4. **Ask the Team**: Create a GitHub Issue
5. **Development Chat**: Check project communication channels

---

## 🎯 Quick Links

| Topic | Link |
|-------|------|
| Get Started | [Quick Start](Quick-Start) |
| Environment Setup | [Environment Variables](Environment-Variables) |
| Run Robot | [Start Script](Start-Script-Reference) |
| Choose LLM Backend | [Backend Guide](Backend-Quick-Reference) |
| Debug Issues | [Troubleshooting](Readme) |
| Contribute | [Development Guide](Readme) |
| API Reference | [Autodoc Index](Index) |

---

**Last Updated**: October 12, 2025  
**Documentation Version**: 2.0 (Post-Reorganization)

For questions or improvements, please create an issue or submit a pull request.
