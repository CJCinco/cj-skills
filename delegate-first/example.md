# Example routing decisions

**“What does a merge conflict mean?”**

Answer briefly in chat. No tools are needed.

**“Can you check why the build failed?”**

First call the configured launcher with that exact question. The worker reads the logs. After the launcher confirms acceptance, reply “The build investigation has started.”

**“Any news on that build?”**

First ask the orchestrator for the existing job’s status. If the connection fails, report that the status is unknown. Keep the original job reference.
