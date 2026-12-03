The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Nov 25 02:42:41 2026 from 107.143.22.216
hermes@d55ba0ed57eb:~$ ls /opt/data/runs/                    
automation1_mcp_vs_skills.md  automation2_study_index.md  automation3_project_checklist.md
hermes@d55ba0ed57eb:~$ scp hermes@209.114.126.91:/opt/data/runs/automation*.md .\runs\
> :wq
ssh: Could not resolve hostname .runs: Name or service not known
scp: Connection closed
hermes@d55ba0ed57eb:~$ scp "hermes@209.114.126.91:/opt/data/runs/automation*.md" ".\runs\"
> 
> :wq
> ^C
hermes@d55ba0ed57eb:~$ 
hermes@d55ba0ed57eb:~$ cat /opt/data/runs/automation1_mcp_vs_skills.md 
# Comparison of MCP Servers vs. Agent Skills vs. Claude Agent SDK

## Comparison Table

| Component             | MCP Servers                                       | Agent Skills                                      | Claude Agent SDK                                 |
|-----------------------|---------------------------------------------------|---------------------------------------------------|---------------------------------------------------|
| **Core Purpose**      | Expose functionalities to a model                 | Encapsulate specific tasks into reusable components | Facilitate execution of skills defined in MCP   |
| **Runtime Architecture** | Server-based approach                            | Modular, script-based approach                    | Script-based interface for skill execution       |
| **When to Use**       | Need for strict protocol enforcement              | Desire for reusable workflows                      | Standardized skill execution                     |
| **Trade-offs**        | Complexity in setup and maintenance               | Modularity and flexibility                         | Dependency on SDK availability                    |

## Checklist for Choosing Between MCP Server, Agent Skill, or Both

- **Define strict protocols**: Use MCP Servers if you need a well-defined protocol for accessing and manipulating a model.
- **Reusable workflows**: Opt for Agent Skills if you want to encapsulate specific tasks into reusable components.
- **Standardized execution**: Utilize the Claude Agent SDK for simplifying the invocation of skills and providing a consistent interface.
- **Flexibility and Control**: Consider using both MCP Servers and Agent Skills for projects requiring both strict protocol enforcement and flexible, modular workflows.