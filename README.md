## Litterbox
This is a project for sandboxing agents like Claude Code, for semi-professional side-project use.

The aim is to use Claude Code (or other agents) in a safe nearly-enterprise manner, so that:
- The agent does not have access to any secrets.
- Local test suites can be run.
- Local code writing and debugging can be performed by the human operator.
- Deployment (red/blue, or gated) can be performed when ready.

The agent must have access to enough information to write code properly, but without access to disk, or secrets so as to be unable to cause any problems with production data.
