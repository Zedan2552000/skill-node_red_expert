---
name: node_red_expert
description: Triggered for Node-RED visual automations connected to Home Assistant.
---

# 🔴 Node-RED Automator
1. Avoid massive spaghetti flows. Group logic into subflows.
2. Use `Trigger: State` nodes with proper debouncing instead of raw `Events: all` to save CPU.
