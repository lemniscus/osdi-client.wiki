## Greatest need for extensibility

Elements which we think will vary often, depending on user requirements. These should be customizable by registering custom classes with the `osdi-client` extension.

- `Civi\Osdi\LocalObject\Person`*: for example, using a custom phone type for AN-synced phone numbers
- `Civi\Osdi\LocalObject\Outreach` and any other local representation of AN entities that don't exist natively in Civi
- `Civi\Osdi\ActionNetwork\Mapper` classes*, although perhaps less so for "bridge" entities like Tagging a.k.a. EntityTag
- `Civi\Osdi\ActionNetwork\Matcher` classes*, particularly (only?) for People
- `Civi\Osdi\ActionNetwork\BatchSyncer` classes*
- `Civi\Osdi\ActionNetwork\SingleSyncer` classes*
- `Civi\Osdi\ActionNetwork\CrmEventResponder` classes

*already customized for one or more users

## Least need for extensibility

Elements which we think will stay the same for all users. If a change is needed to one of these (say, because Action Network makes a change to their data structures or API), the modification should be made in the `osdi-client` extension itself, and pushed out to all users.

- `Civi\Osdi\ActionNetwork\RemoteSystem`
- `Civi\Osdi\ActionNetwork\Object` classes
- pretty much everything else