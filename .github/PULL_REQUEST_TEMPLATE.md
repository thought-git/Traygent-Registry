## Component / Translation Submission Checklist

### Type / 类型
- [ ] Language Pack (`locale-pack`) — new language or translation improvement
- [ ] Agent Adapter (`agent-adapter`) — new agent or update

### Details / 说明
- **Component ID**:
- **Version**:
- **Target Host / Language**:
- **Summary of changes**:

### Verification / 校验清单
- [ ] Passed `dock-ctl.exe component validate <dir>` with `0` errors
- [ ] Packed `.tgcomp` placed under `packages/` and `registry.json` regenerated via `dock-ctl.exe component build-registry`
- [ ] Tested installing & running in Traygent on Windows 11
- [ ] (For `agent-adapter`) Confirmed Fail-Open behavior when `dock-hub` is offline or timed out
