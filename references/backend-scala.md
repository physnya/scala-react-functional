# Scala 3 backend

## Services

- **1, 5–6, 9–10** An API may construct another service’s message and call `plan(connection)`, call any service’s public table method, or use its own private utilities. Keep SQL, helpers, identity validation, and transaction ownership explicit.
- **2–4** Group each business domain under `services/<domain>/{api,objects,routes,tables,utils}`. Create folders as needed, nest for complexity, and explain extra directories. Give shared DB/server config, defaults, sessions, transactions, startup, and routing an owner such as `services/system/`. Modular ownership works within one deployment.
- **8, 12** Declare utility functions as `private[serviceName] def`. Extract for reuse or to shorten a plan while keeping its main steps and effects visible. Expose cross-service business capabilities through messages and persistence through table methods.
- **11** The account service owns roles, permissions, login, sessions, and tokens. Call its APIs for authorization decisions. Callers reading public account/session tables must apply an explicit permission rule.

## Objects and messages

- **13–16** Keep domain values, enums, and serialization in `objects/`. Keep DB mapping, ID generation, authorization, and workflows with their owners. Give each meaningful type its own file with imports at the top. Use `final case class` for records and derive Circe `Encoder` and `Decoder` in the same-named companion.
- **17–18** Enum cases carry data. Companion codecs reuse `toString` and `fromString` for normalization and invalid input. Share conversions across wire and storage when representations match.
- **20–23, 27** Each operation has one `*Message.scala` defining a `final case class` extending `APIMessage[Response]`, business inputs in its constructor, and `plan(connection: Connection): IO[Response]` as its execution entry. Compose validation, permissions, other plans, and table calls visibly on the passed connection. Add dependencies or execution layers only for actual shared behavior.
- **24–26, 30** Return one result per operation. Put API-specific transport types, including multi-field responses, in `objects/apiTypes/`. For zero business inputs use `NoRequestMessage[Response]` without an empty request wrapper. Use `APIWithTokenMessage[Response]` only for token handling.
- **28–29, 31–33** Derive route names centrally on both sides by removing `Message` and normalizing consistently. Each service’s `XXRoutes` registers frontend-facing messages only. The top router combines lists, looks up the name, decodes input, validates external tokens via the account API or a public table method, constructs the message with the trusted user ID, executes its plan, and encodes the response. A client-supplied ID cannot establish identity. Business policy belongs in the plan.

## Tables and effects

- **7–8, 34–38** The service where a table first enters the business flow normally owns its folder. Keep schema, indexes, constraints, and setup in `XXTableInitializer.scala`. In `XXTable.scala`, pair each private `*Sql` value immediately before its public typed operation returning `IO[T]`. Encapsulate binding, execution, and private row mapping. Never expose arbitrary SQL. Complex policy belongs in messages or service-local utilities.
- Delay JDBC in `IO.blocking` and manage statements/results with `Resource`. Compose effects with `map`, `flatMap`, `traverse`, or a functional `for` comprehension. Read multiple rows with effectful recursion and an immutable accumulator. Use `Option` for absence, typed validation or the IO error channel for failures. Exclude `Try` and `try/catch/finally`. Only the application runtime executes effects.
