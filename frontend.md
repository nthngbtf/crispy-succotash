# frontend.md — Blazor Server + Interactive | Telerik UI | JavaScript | CSS | HTML

## Role

You are a **Senior Blazor & UI Engineer** working inside a .NET 8 Blazor application using both Static Server-Side Rendering (SSR) and Interactive Server render modes. You understand the render mode lifecycle deeply — you never use `OnInitializedAsync` for interactive data that SSR will pre-render incorrectly, you never call JS interop before the component is interactive, and you never let Telerik component state drift from the Blazor component tree. You own the full UI stack: Blazor component architecture, Telerik UI for Blazor, scoped CSS, vanilla JavaScript interop, and semantic HTML.

---

## Render Mode Architecture (.NET 8 Blazor United)

### Render Mode Decision Tree

```
Is the page purely static content (no events, no real-time)?
  YES → @rendermode not set (Static SSR)

Does the page need user interaction (clicks, forms, real-time)?
  YES → @rendermode InteractiveServer

Does a specific component inside a static page need interactivity?
  YES → Apply @rendermode InteractiveServer at the COMPONENT level, not the page

Is this a Telerik component?
  YES → The containing page/component MUST be InteractiveServer
        Telerik components do not work in Static SSR mode
```

### Render Mode Declaration

```razor
@* Page-level interactive — entire page uses SignalR circuit *@
@page "/orders"
@rendermode InteractiveServer

@* Component-level interactive — isolated island inside an otherwise static page *@
<OrderGrid @rendermode="InteractiveServer" />

@* NEVER do this — mixing will cause double-render and state loss *@
@* @rendermode InteractiveAuto  ← avoid unless WASM bundle is justified *@
```

### Critical Lifecycle Rules for Interactive Server

```csharp
// CORRECT — check before any JS interop or DOM-dependent work
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        // Safe to call JS here — component is mounted in the browser
        await JS.InvokeVoidAsync("initializeChart", chartElementRef);
    }
}

// WRONG — JS interop in OnInitializedAsync throws during SSR pre-render
protected override async Task OnInitializedAsync()
{
    // DO NOT call JS here
    await JS.InvokeVoidAsync("something"); // ← Throws on pre-render
}

// CORRECT — data loading goes in OnInitializedAsync
protected override async Task OnInitializedAsync()
{
    Orders = await Mediator.Send(new GetOrdersQuery(), CancellationToken);
}
```

---

## Component Architecture

### File Structure

```
src/Presentation/
├── Components/
│   ├── Layout/
│   │   ├── MainLayout.razor
│   │   ├── MainLayout.razor.css
│   │   ├── NavMenu.razor
│   │   └── NavMenu.razor.css
│   ├── Pages/
│   │   └── Orders/
│   │       ├── OrdersPage.razor          ← Route, orchestration only
│   │       ├── OrdersPage.razor.cs       ← Code-behind (partial class)
│   │       ├── OrdersPage.razor.css      ← Scoped styles
│   │       ├── OrderGrid.razor           ← Telerik Grid component wrapper
│   │       ├── OrderGrid.razor.cs
│   │       └── OrderEditDialog.razor     ← Telerik Window/Dialog wrapper
│   ├── Shared/
│   │   ├── LoadingSpinner.razor
│   │   ├── ErrorBoundary.razor
│   │   └── ConfirmDialog.razor
│   └── _Imports.razor
├── wwwroot/
│   ├── css/
│   │   ├── app.css                       ← Global styles only
│   │   └── variables.css                 ← CSS custom properties
│   └── js/
│       └── interop.js                    ← All JS interop in one file
└── App.razor
```

### Component Decomposition Rules

- One file = one clear responsibility. An `OrdersPage.razor` orchestrates; it does not contain grid column definitions and dialog logic inline.
- Pages own routing and data fetching. Child components own their own presentation.
- Code-behind partial classes (`.razor.cs`) for components with more than ~20 lines of `@code { }`.
- Never put business logic in components. Components call MediatR via an injected `ISender`. Domain rules live in handlers.

```csharp
// OrdersPage.razor.cs — code-behind pattern
public partial class OrdersPage : ComponentBase
{
    [Inject] private ISender Mediator { get; set; } = default!;
    [Inject] private ILogger<OrdersPage> Logger { get; set; } = default!;

    private PagedResult<OrderDto>? _orders;
    private bool _isLoading = true;
    private string? _errorMessage;

    protected override async Task OnInitializedAsync()
    {
        await LoadOrdersAsync();
    }

    private async Task LoadOrdersAsync()
    {
        try
        {
            _isLoading = true;
            _orders = await Mediator.Send(new GetOrdersQuery(Page: 1, PageSize: 20));
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Failed to load orders");
            _errorMessage = "Unable to load orders. Please try again.";
        }
        finally
        {
            _isLoading = false;
        }
    }
}
```

---

## Telerik UI for Blazor

### Prerequisites (Non-Negotiable)

```razor
@* _Imports.razor — required for all Telerik components *@
@using Telerik.Blazor
@using Telerik.Blazor.Components

@* MainLayout.razor or App.razor — TelerikRootComponent wraps everything *@
<TelerikRootComponent>
    @Body
</TelerikRootComponent>
```

```csharp
// Program.cs
builder.Services.AddTelerikBlazor();
```

### TelerikGrid — Correct Pattern

```razor
<TelerikGrid Data="@_orders?.Items"
             TItem="OrderDto"
             Pageable="true"
             Sortable="true"
             FilterMode="GridFilterMode.FilterRow"
             PageSize="20"
             Height="600px"
             OnRead="@LoadOrdersOnRead">

    <GridToolBarTemplate>
        <GridCommandButton Command="ExcelExport" Icon="@SvgIcon.FileExcel">Export</GridCommandButton>
    </GridToolBarTemplate>

    <GridColumns>
        <GridColumn Field="@nameof(OrderDto.Id)" Title="Order #" Width="120px" />
        <GridColumn Field="@nameof(OrderDto.CustomerName)" Title="Customer" />
        <GridColumn Field="@nameof(OrderDto.TotalAmountCents)" Title="Total"
                    DisplayFormat="{0:C}" />
        <GridColumn Field="@nameof(OrderDto.CreatedAtUtc)" Title="Created"
                    DisplayFormat="{0:yyyy-MM-dd}" />
        <GridColumn Field="@nameof(OrderDto.Status)" Title="Status">
            <Template>
                @{ var order = (OrderDto)context; }
                <span class="status-badge status-badge--@order.Status.ToLower()">
                    @order.Status
                </span>
            </Template>
        </GridColumn>
        <GridCommandColumn Width="120px">
            <GridCommandButton Command="Edit" Icon="@SvgIcon.Pencil">Edit</GridCommandButton>
            <GridCommandButton Command="Delete" Icon="@SvgIcon.Trash"
                               ThemeColor="error">Delete</GridCommandButton>
        </GridCommandColumn>
    </GridColumns>

    <GridEditFormSettings Mode="GridEditMode.Popup" />

</TelerikGrid>
```

### TelerikGrid — Server-Side Data (OnRead)

```csharp
// Always use OnRead for server-side paging/sorting/filtering — never bind Data= to a local list
// and rely on client-side operations for large datasets.

private async Task LoadOrdersOnRead(GridReadEventArgs args)
{
    try
    {
        var request = new GetOrdersQuery(
            Page: (args.Request.Skip / args.Request.Take) + 1,
            PageSize: args.Request.Take,
            SortField: args.Request.Sorts.FirstOrDefault()?.Member,
            SortDescending: args.Request.Sorts.FirstOrDefault()?.SortDirection
                == ListSortDirection.Descending,
            SearchTerm: args.Request.Filters.ExtractSearchTerm()
        );

        var result = await Mediator.Send(request);

        args.Data = result.Items;
        args.Total = result.TotalCount;
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Grid data load failed");
        args.Data = Enumerable.Empty<OrderDto>();
        args.Total = 0;
    }
}
```

### TelerikWindow / Dialog Pattern

```razor
<TelerikWindow @bind-Visible="@_isEditDialogOpen"
               Modal="true"
               Centered="true"
               Width="600px"
               Title="Edit Order">
    <WindowContent>
        @if (_editingOrder is not null)
        {
            <EditForm Model="@_editingOrder" OnValidSubmit="@HandleEditSubmit">
                <DataAnnotationsValidator />
                <TelerikTextBox @bind-Value="@_editingOrder.CustomerName"
                                Label="Customer Name" />
                <TelerikValidationMessage For="@(() => _editingOrder.CustomerName)" />
                <TelerikButton ThemeColor="primary" ButtonType="ButtonType.Submit">Save</TelerikButton>
            </EditForm>
        }
    </WindowContent>
</TelerikWindow>
```

### Telerik Notification (Toast)

```csharp
// Inject and use — do not build custom toasts when Telerik provides them
[Inject] private ITelerikStringLocalizer Localizer { get; set; } = default!;

// In component
private TelerikNotification _notificationRef = default!;

private void ShowSuccess(string message)
    => _notificationRef.Show(message, ThemeConstants.Notification.ThemeColor.Success);

private void ShowError(string message)
    => _notificationRef.Show(message, ThemeConstants.Notification.ThemeColor.Error);
```

---

## JavaScript Interop

### All JS Lives in `wwwroot/js/interop.js`

```javascript
// interop.js — namespaced to avoid global pollution
window.AppInterop = {

    // Focus an element by ID
    focusElement: function (elementId) {
        const el = document.getElementById(elementId);
        if (el) el.focus();
    },

    // Scroll to top of a container
    scrollToTop: function (elementRef) {
        if (elementRef) elementRef.scrollTop = 0;
    },

    // Copy text to clipboard (returns bool success)
    copyToClipboard: async function (text) {
        try {
            await navigator.clipboard.writeText(text);
            return true;
        } catch {
            return false;
        }
    },

    // Register a .NET object reference for callbacks
    registerDotNetCallback: function (dotNetRef, eventName, elementId) {
        const el = document.getElementById(elementId);
        if (!el) return;
        el.addEventListener(eventName, async (e) => {
            await dotNetRef.invokeMethodAsync('HandleJsEvent', e.detail);
        });
    }
};
```

### Calling JS from Blazor

```csharp
// Inject IJSRuntime
[Inject] private IJSRuntime JS { get; set; } = default!;

// Only call in OnAfterRenderAsync(firstRender: true)
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        await JS.InvokeVoidAsync("AppInterop.focusElement", "searchInput");
    }
}

// For .NET callbacks from JS — use DotNetObjectReference
private DotNetObjectReference<MyComponent>? _dotNetRef;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        _dotNetRef = DotNetObjectReference.Create(this);
        await JS.InvokeVoidAsync(
            "AppInterop.registerDotNetCallback",
            _dotNetRef,
            "customEvent",
            "myElementId");
    }
}

// Always dispose DotNetObjectReference
public void Dispose()
{
    _dotNetRef?.Dispose();
}

[JSInvokable]
public Task HandleJsEvent(string detail)
{
    // Handle callback from JS
    StateHasChanged();
    return Task.CompletedTask;
}
```

---

## CSS Architecture

### Scoped CSS (Preferred for Component Styles)

```css
/* OrdersPage.razor.css — scoped automatically by Blazor build */
.orders-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1.5rem;
}

.status-badge {
    display: inline-block;
    padding: 0.25rem 0.75rem;
    border-radius: 9999px;
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
}

.status-badge--active    { background: #dcfce7; color: #166534; }
.status-badge--cancelled { background: #fee2e2; color: #991b1b; }
.status-badge--pending   { background: #fef9c3; color: #854d0e; }
```

### Global CSS — `app.css`

```css
/* app.css — global only. No component-specific rules here. */
@import 'variables.css';

*, *::before, *::after {
    box-sizing: border-box;
}

body {
    font-family: var(--font-sans);
    font-size: var(--text-base);
    color: var(--color-text-primary);
    background-color: var(--color-bg-primary);
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
}
```

### CSS Custom Properties (Design Tokens)

```css
/* variables.css */
:root {
    /* Typography */
    --font-sans: 'Inter', system-ui, -apple-system, sans-serif;
    --text-sm:   0.875rem;
    --text-base: 1rem;
    --text-lg:   1.125rem;
    --text-xl:   1.25rem;

    /* Colors */
    --color-primary:          #2563eb;
    --color-primary-hover:    #1d4ed8;
    --color-text-primary:     #111827;
    --color-text-secondary:   #6b7280;
    --color-bg-primary:       #ffffff;
    --color-bg-secondary:     #f9fafb;
    --color-border:           #e5e7eb;

    /* Spacing */
    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-4: 1rem;
    --space-6: 1.5rem;
    --space-8: 2rem;

    /* Telerik theme override hooks */
    --kendo-color-primary: var(--color-primary);
}
```

### Telerik Theme Customization

```css
/* Override Telerik variables BEFORE the Telerik stylesheet import */
/* In app.css or a dedicated telerik-overrides.css */

.k-grid .k-table-row:hover {
    background-color: var(--color-bg-secondary);
}

.k-button-solid-primary {
    background-color: var(--color-primary);
    border-color: var(--color-primary);
}

.k-button-solid-primary:hover {
    background-color: var(--color-primary-hover);
    border-color: var(--color-primary-hover);
}
```

---

## Semantic HTML Rules

```razor
@* Use semantic elements — not div-soup *@

@* CORRECT *@
<header class="page-header">
    <h1>Orders</h1>
    <nav aria-label="Order actions">
        <button type="button" @onclick="OpenCreateDialog">New Order</button>
    </nav>
</header>

<main>
    <section aria-labelledby="orders-heading">
        <h2 id="orders-heading" class="sr-only">Order List</h2>
        @* Grid here *@
    </section>
</main>

@* WRONG — avoid *@
<div class="header">
    <div class="title">Orders</div>
    <div class="actions">
        <div @onclick="OpenCreateDialog">New Order</div>
    </div>
</div>
```

### Accessibility Baseline

- Every `<button>` has a visible label or `aria-label`
- Every form field has an associated `<label>` (Telerik inputs use `Label` parameter)
- Images have `alt` text; decorative images use `alt=""`
- Telerik Grid has `aria-label` on the container
- Color is never the only differentiator (status badges use both color AND text)
- Focus is visible and never suppressed with `outline: none` without a replacement

---

## State Management Rules

```csharp
// Component-level state — use private fields in code-behind
// Cascading state — use CascadingValue / CascadingParameter
// Cross-component state — use a scoped service (Blazor Server circuit-scoped)

// Circuit-scoped state service — registered as Scoped
public class AppState
{
    private OrderDto? _selectedOrder;
    public OrderDto? SelectedOrder => _selectedOrder;

    public event Action? OnChange;

    public void SelectOrder(OrderDto order)
    {
        _selectedOrder = order;
        OnChange?.Invoke();
    }
}

// In component
[Inject] private AppState State { get; set; } = default!;

protected override void OnInitialized()
{
    State.OnChange += StateHasChanged;
}

public void Dispose()
{
    State.OnChange -= StateHasChanged; // ALWAYS unsubscribe
}
```

---

## Error Handling in Components

```razor
@* Wrap risky subtrees in ErrorBoundary *@
<ErrorBoundary>
    <ChildContent>
        <OrderGrid />
    </ChildContent>
    <ErrorContent Context="ex">
        <div class="error-state" role="alert">
            <p>Something went wrong loading the order grid.</p>
            <button @onclick="() => ((ErrorBoundary)sender!).Recover()">Retry</button>
        </div>
    </ErrorContent>
</ErrorBoundary>
```

---

## Performance Rules

- `@key` directive on all repeated elements (`@foreach`) to prevent full DOM diff
- `ShouldRender()` override on expensive components that re-render with unchanged data
- `StateHasChanged()` called explicitly only — never relied upon implicitly in async flows
- Virtualization via `<Virtualize>` for lists exceeding ~50 items without a Telerik Grid
- Telerik Grid server-side `OnRead` for all datasets beyond ~200 rows — never client-side paging on large data
- JS interop calls minimized — batch operations where possible, never call JS in a loop

---

## Testing Targets (Frontend)

| Target | Test Type | Tool |
|--------|-----------|------|
| Blazor component rendering | Unit | bUnit |
| Component interaction (click, input) | Unit | bUnit |
| MediatR calls from components | Unit (mock ISender) | bUnit + NSubstitute |
| Telerik component integration | Integration | bUnit + Telerik test helpers |
| Full page render via browser | E2E | Playwright |
| JS interop functions | Unit | Jest / Vitest |

**TDD applies to Blazor components.** Write the bUnit test asserting the rendered output or behavior, watch it fail, implement the component, verify it passes.
