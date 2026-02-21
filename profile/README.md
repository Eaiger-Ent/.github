# Eaiger Enterprises

Technical and organizational documentation repositories.

## Repositories

### Documentation Repositories

1. **[eaiger-product-development-standards](../eaiger-product-development-standards)**
   - Implementation guidance for Product Teams
   - AI rules, technical standards, implementation tasks
   - **Users**: Product Teams (daily), Security (maintain)

2. **[eaiger-security-compliance](../eaiger-security-compliance)**
   - Security operations workspace
   - Assessments, compliance, policies
   - **Users**: Security Team (workspace), Operations (compliance)

3. **[eaiger-governance](../eaiger-governance)**
   - ADRs and strategic planning
   - Cross-cutting architectural decisions
   - **Users**: All groups (filtered access)

4. **[eaiger-business-operations](../eaiger-business-operations)**
   - HR, finance, legal operations
   - **Users**: Operations & People, C-Grades

### Code Repositories

1. **[eaiger-infrastructure-automation](../eaiger-infrastructure-automation)**
   - Infrastructure automation scripts
   - Python, Terraform/OpenTofu, CI/CD
   - **Users**: Platform Team (execute), others (read)

### Shared Configuration

1. **[eaiger-claude-config](../eaiger-claude-config)**
   - Shared Claude Code skills and commands for all Eaiger repositories
   - Cloned as `.claude/` at the workspace root; auto-available in all sessions
   - **Users**: All teams (consume), Engineering (maintain)

## Navigation

**For Product Teams:**

- Start with [Product Development Standards](../eaiger-product-development-standards)
- Reference [Governance](../eaiger-governance) for ADRs

**For Security Team:**

- Workspace: [Security & Compliance](../eaiger-security-compliance)
- Maintain: [Product Development Standards](../eaiger-product-development-standards) (security content)
- Review: [Governance](../eaiger-governance) (all ADRs)

**For C-Grades:**

- Overview: [Governance](../eaiger-governance)
- Security status: [Security & Compliance](../eaiger-security-compliance)
- Operations: [Business Operations](../eaiger-business-operations)

**For Platform Team:**

- Execute: [Infrastructure Automation](../eaiger-infrastructure-automation)
- Reference: [Product Development Standards](../eaiger-product-development-standards)
