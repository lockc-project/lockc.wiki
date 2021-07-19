Draft design document about how we would like to define policies.

The following tables try to define each **policy's behavior** towards **actions** (which are going to be, directly or indirectly, caught by LSM hooks).

This table lists what Kubernetes community agreed on their [latest proposal](https://docs.google.com/document/d/1dpfDF3Dk4HhbQe74AyCpzUYMjp4ZhiEgGXSMpVWLlqQ/edit)

|            | restricted | baseline  | privileged |
|------------|------------|-----------|------------|
| Host ports | forbidden  | forbidden | allowed    |

This table lists our ideas:

|                    | restricted | baseline                               | privileged |
|--------------------|------------|----------------------------------------|------------|
| Kernel logs        | forbidden  | forbidden                              | allowed    |
| Host mounts        | forbidden  | only `/home` and `/var/container-data` | allowed    |
| Using root account | forbidden  | allowed                                | allowed    |
| `--device`         | forbidden  | allowed (not fully sure tho)           | allowed    |