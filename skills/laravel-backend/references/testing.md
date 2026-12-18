# Testing

Test meaningful business behavior at the boundary that owns it, keep each test in a persistent owning file, and verify changes by impact. "Feature-focused" describes what a test proves: functional behavior and regression protection. Laravel's `tests/Feature` directory describes how a test runs: with the application booted. Action, HTTP, and workflow tests normally all live under `tests/Feature`.

## Test layers and ownership

| Layer | Owner | Default file | Verifies |
| --- | --- | --- | --- |
| Action | One meaningful Action | `tests/Feature/{Domain}/{Action}Test.php` | Business operations and observable outcomes, invoking the Action directly where practical |
| HTTP | One controller | `tests/Feature/{Domain}/{Controller}Test.php` | Routes, middleware, authentication, authorization, FormRequest validation, and response contracts |
| Workflow (E2E) | One critical user journey | `tests/Feature/Workflows/{Journey}Test.php` | That a multi-step journey completes through real entry points |
| Unit | Pure logic | `tests/Unit/...` | Calculations, value objects, and isolated utilities without unnecessary Laravel bootstrapping or database access |

Integration tests that require actual third-party services are explicitly separated; fake or mock external services in ordinary tests.

```text
app/Actions/Products/
├── CreateProductAction.php
└── PublishProductAction.php
app/Http/Controllers/ProductController.php

tests/
├── Feature/
│   ├── Products/
│   │   ├── CreateProductActionTest.php
│   │   ├── PublishProductActionTest.php
│   │   └── ProductControllerTest.php
│   └── Workflows/
│       └── ProductPublishingJourneyTest.php
└── Unit/
```

Ownership rules:

- When behavior changes, update its owning test file. Do not create a test file per task, ticket, bug fix, or endpoint.
- Create a new test file only for a new owner (such as a new Action, controller, entry point, shared behavior, or genuinely distinct critical journey), when tests need a separate environment (actual third-party services, a database engine the default suite cannot provide, a browser), or when the project already splits files intentionally.
- If an existing owner has no test file, create its single owning file using the convention above.
- Other entry points, such as Commands, Jobs, Listeners, and Livewire or Inertia components, follow the same principle: update their existing owning tests when behavior changes, and create a new file only for a genuinely new owner or justified testing boundary. Follow the project's existing layout for them.
- Test shared behavior, such as middleware, named rate limiters, traits, or reusable utilities, once at the boundary that owns it. Do not copy identical tests into every consumer's file or assign the behavior to an arbitrary consumer; a consumer asserts only that it applies the shared behavior when that is part of its own contract. Shared rate limiters still meet every requirement in the [rate limiting reference](rate-limiting.md).
- Group related scenarios inside the owning file, such as with Pest `describe()` blocks or PHPUnit test methods and data providers, rather than splitting it.
- Follow intentional, consistent project conventions where they differ; do not reorganize existing tests solely to match this layout.

This organizes tests; it does not require an Action for every operation, a test for every method, or Actions, Services, Repositories, or other abstractions introduced solely for testability.

Actions own business workflows; controllers orchestrate HTTP; Policies own resource authorization; FormRequests own input validation and may handle request-level authorization. Test each responsibility at its boundary, respecting the project's authorization convention. HTTP tests prove the endpoint's contract; they do not repeat the Action's business scenarios. Assert public behavior and durable state rather than private implementation details.

## Choosing scenarios

Read the owning file and its existing coverage before writing anything. Then:

- Add only meaningful missing scenarios, chosen from the owner's actual responsibilities. For Actions: successful execution, business validation and rejected operations, state transitions, persistence and consistency, transaction rollback, duplicates and idempotency, concurrency-sensitive behavior, and relevant events, jobs, or notifications. For controllers: authentication, allowed and denied authorization, validation, status codes, response shape, and route-specific rate limits.
- When behavior changes, revise or remove assertions that describe the old behavior instead of adding tests beside them. Remove tests for behavior that no longer exists.
- Preserve valid regression coverage. A bug fix adds or adjusts a regression scenario in the owning file.
- Not every owner needs every scenario. Do not add empty, placeholder, or redundant tests, or tests merely to increase counts.

Use descriptive names that communicate business behavior. Prefer Pest when the inspected project already uses it; otherwise match its existing runner, including PHPUnit, without requiring a conversion. For example, in a Pest project using the Department Action and factory from the [CRUD example](../examples/department-crud.md), the owning `tests/Feature/Departments/CreateDepartmentActionTest.php` could contain:

```php
<?php

use App\Actions\Departments\CreateDepartmentAction;
use App\Models\Department;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('creates a department with the supplied attributes', function () {
    $department = app(CreateDepartmentAction::class)->handle([
        'code' => 'ENG',
        'name' => 'Engineering',
        'status' => 'active',
    ]);

    expect($department)->toBeInstanceOf(Department::class);
    $this->assertDatabaseHas('departments', [
        'id' => $department->id,
        'code' => 'ENG',
        'name' => 'Engineering',
        'status' => 'active',
    ]);
});
```

Adapt namespaces and APIs to the project. For queued, evented, mailed, or notified work, use framework fakes and assert dispatch or content when part of the contract. Control time for temporal behavior. Keep tests deterministic and compatible with the installed Laravel version.

## Workflow (E2E) tests

Workflow tests protect a small number of critical user journeys, such as registration through first order or request submission through approval.

- By default, write backend HTTP journey tests in the project's existing runner: a sequence of real requests through routes, middleware, and controllers, kept in `tests/Feature/Workflows/`.
- Use browser E2E only when the project already uses an established browser-testing tool, and follow that tool's location and conventions. Never introduce a new E2E framework unless explicitly requested.
- When an existing journey changes, update its workflow test. Create a new one only for a genuinely distinct and important journey, not for each task or process adjustment.
- Assert journey milestones: each step succeeds, hands off correctly, and reaches the expected final state. Leave business-rule edge cases to Action tests and validation or authorization matrices to HTTP tests.

## Database safety

Tests must never modify development, staging, or production databases. Before running database tests, inspect the effective test configuration and connection target; never assume `.env.testing` is safe. Use an isolated testing database or an appropriate isolated in-memory database, `RefreshDatabase` or equivalent isolation where applicable, and factories for relevant test data. Obtain explicit approval before running destructive commands against an existing database. When SQLite cannot reproduce relevant MySQL behavior, also verify against an isolated MySQL test database.

## Impact-based verification

For every behavior change:

1. Map the impact: affected Actions, controllers and endpoints, workflows, and shared code such as models, traits, middleware, Policies, migrations, configuration, and base classes.
2. Locate the owning test files.
3. Update owning tests for changed behavior and add only meaningful missing scenarios. A request to verify or run tests is not by itself a reason to create tests.
4. Run the affected test files first, using the project's runner with paths or filters.
5. Expand verification when the change touches shared code, authentication, authorization, migrations, financial logic, or critical workflows: run the related domain tests, the affected workflow tests, or the full suite as the risk warrants. Do not run the full suite after every minor change; if CI already runs it, do not duplicate that work locally without reason.
6. Report which tests ran, their results, and remaining coverage gaps. Do not report the task as fully verified if relevant tests were not executed.
