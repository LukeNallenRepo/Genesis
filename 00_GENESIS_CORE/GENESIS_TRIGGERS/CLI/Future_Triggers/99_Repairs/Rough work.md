
UPDATE:
AI_MASTER/01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/CLI/Future_Triggers/DepartmentGen

USING THE TEMPLATE IN:
AI_MASTER/01_GENESIS/00_GENESIS_CORE/GENESIS_TEMPLATES/01_Triggers/TEMPLATE.md

Poulate into
AI_MASTER/02_AGENT_MASTER/01_AGENTS/DEPARTMENTS/

AI_MASTER/02_AGENT_MASTER/01_AGENTS/DEPARTMENTS/department_name (where department name is the name passed on the departmentGen parameter) which becomes the root working directory for agent generation 
├── Example_AGENT1
├── example_AGENT2



Decide architecture for agent generation after a department is specified 

Connect agent router per project to agent master root and find agents from there, or create a connector to manually connect a project to its agents and agents to skills etc etc 