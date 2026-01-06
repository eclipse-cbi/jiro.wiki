By default, anonymous users have `Overall/Read` access to all public Jenkins instances. Eclipse committers have `Job/Extended Read` permissions on all public Jenkins instances. Project committers have even more permissions to create, configure or delete jobs and builds. Permissions are set additively.

| Role | Permissions| 
|------|------------|
| Anonymous | `Overall/Read` and `Job/Read`
| Eclipse committers | `Job/Extended Read` |
| Project committers | `Job/Build`, `Job/Cancel`, `Job/Configure`, `Job/Create`, `Job/Delete`, `Job/Move`, `Job/Workspace` |

Jenkins Authentication and permissions are based on LDAP groups. If you are a committer on a project, you will be added to the project's LDAP group (e.g. `technology.cbi`).

Permissions can also be set on a job level, for example to give a project contributor (temporary) permissions to configure or build a specific job. This should only be done with keeping the principle of least privilege in mind.