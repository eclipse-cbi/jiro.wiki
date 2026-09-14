Anonymous users used to have `Overall/Read` access to all public Jenkins instances. Due to malicious traffic patterns, we had to remove this permission. Eclipse committers have `Job/Extended Read` permissions on all public Jenkins instances. Project committers have even more permissions to create, configure, or delete jobs and builds. Permissions are set additively.

| Role | Permissions| 
|------|------------|
| Anonymous | No permissions |
| Eclipse users | `Overall/Read, Job/Read` |
| Eclipse committers | `Job/Extended Read` |
| Project committers | `Job/Build`, `Job/Cancel`, `Job/Configure`, `Job/Create`, `Job/Delete`, `Job/Move`, `Job/Workspace` |

Jenkins Authentication and permissions are based on LDAP groups. If you are a committer on a project, you will be added to the project's LDAP group (e.g. `technology.cbi`) automatically.

Permissions can also be set on a job level. For example, to give a project contributor (temporary) permissions to configure or build a specific job. In general, this is not recommended. If it is still required, the principle of least privilege should be kept in mind.

See also [Can projects get admin access on their jiro JIPP?](https://github.com/eclipse-cbi/jiro/wiki/FAQ/_edit#can-projects-get-admin-access-on-their-jiro-jipp)