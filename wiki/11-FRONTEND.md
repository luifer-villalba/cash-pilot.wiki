# Chapter 11: Frontend Architecture

CashPilot uses server-rendered templates with progressive enhancement via HTMX, styled with Tailwind CSS and DaisyUI components. This chapter covers the frontend stack, patterns, and best practices.

## Technology Stack

**Server-Rendered Templates:**
- Jinja2 for template rendering
- FastAPI template responses
- No build step required

**Interactivity:**
- HTMX 1.9.10 for dynamic updates
- Minimal custom JavaScript
- Progressive enhancement approach

**Styling:**
- Tailwind CSS 4.1.18 utility-first
- DaisyUI 5.5.14 component library
- PostCSS for processing

**Internationalization:**
- Babel for translations
- Spanish (Paraguay) primary
- English fallback

## Base Template Structure

### base.html

```jinja
{# File: templates/base.html #}
<!DOCTYPE html>
<html lang="{{ locale or 'es' }}" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}CashPilot{% endblock %}</title>
    
    <!-- Tailwind CSS + DaisyUI -->
    <link rel="stylesheet" href="{{ url_for('static', path='css/main.css') }}">
    
    <!-- HTMX -->
    <script src="https://unpkg.com/htmx.org@1.9.10"></script>
    
    <!-- Locale Detection -->
    <script>
        function detectLocale() {
            const params = new URLSearchParams(window.location.search);
            const queryLang = params.get('lang');
            if (queryLang && ['es', 'en'].includes(queryLang)) return queryLang;
            
            const browserLang = navigator.language.split('-')[0].toLowerCase();
            return browserLang === 'es' ? 'es' : 'en';
        }
        window.LOCALE = detectLocale();
        window.CURRENCY_LOCALE = 'es-PY';
    </script>
    
    {% block extra_head %}{% endblock %}
</head>
<body class="flex flex-col min-h-screen bg-base-100">
    <!-- Navbar -->
    {% include 'partials/navbar.html' %}
    
    <!-- Flash Messages -->
    {% include 'partials/flash_messages.html' %}
    
    <!-- Main Content -->
    <main class="flex-1 container mx-auto px-4 py-6">
        {% block content %}{% endblock %}
    </main>
    
    <!-- Footer -->
    <footer class="footer footer-center p-4 bg-base-200 text-base-content">
        <div>
            <p>© 2025 CashPilot - Paraguay</p>
        </div>
    </footer>
    
    {% block extra_scripts %}{% endblock %}
</body>
</html>
```

## HTMX Patterns

### Pattern 1: Partial Page Updates

```jinja
{# File: templates/sessions/index.html #}
<div id="sessions-table"
     hx-get="/sessions/table"
     hx-trigger="load"
     hx-swap="innerHTML"
     hx-indicator="#loading-spinner">
    <!-- Initial skeleton -->
    <div class="loading loading-spinner loading-lg"></div>
</div>
```

**Endpoint:**
```python
# File: src/cashpilot/api/routes/dashboard.py
@router.get("/sessions/table")
async def sessions_table(
    request: Request,
    db: AsyncSession = Depends(get_db),
):
    """Return sessions table HTML partial."""
    sessions = await get_sessions(db)
    return templates.TemplateResponse(
        request,
        "partials/sessions_table.html",
        {"sessions": sessions}
    )
```

### Pattern 2: Form Submission with Redirect

```jinja
{# File: templates/sessions/create_session.html #}
<form hx-post="/sessions"
      hx-swap="none"
      hx-on::after-request="if(event.detail.successful) window.location='/'"
      class="space-y-4">
    <input type="text" name="business_id" class="input input-bordered">
    <button type="submit" class="btn btn-primary">
        <span class="loading loading-spinner loading-xs htmx-indicator" 
              id="submit-loading"></span>
        {{ _('Create Session') }}
    </button>
</form>
```

### Pattern 3: Inline Edit with Auto-Focus

```jinja
{# File: templates/sessions/line_items.html #}
<button hx-post="/sessions/{{ session.id }}/transfer-items"
        hx-target="#transfer-items-list"
        hx-swap="beforeend"
        hx-indicator="#add-transfer-loading"
        hx-on::after-swap="document.getElementById('transfer-description')?.focus()">
    {{ _('Add Transfer') }}
</button>
```

### Pattern 4: Delete with Confirmation

```jinja
<button hx-delete="/sessions/{{ session.id }}"
        hx-confirm="{{ _('Are you sure you want to delete this session?') }}"
        hx-swap="none"
        hx-on::after-request="if(event.detail.successful) window.location='/'"
        class="btn btn-error">
    {{ _('Delete') }}
</button>
```

## DaisyUI Components

### Cards

```jinja
<div class="card bg-base-100 shadow-md border border-base-300">
    <div class="card-body">
        <h2 class="card-title">{{ _('Session Details') }}</h2>
        <p>{{ session.business.name }}</p>
        <div class="card-actions justify-end">
            <button class="btn btn-primary">{{ _('Edit') }}</button>
        </div>
    </div>
</div>
```

### Stats

```jinja
<div class="stats shadow">
    <div class="stat">
        <div class="stat-title">{{ _('Total Sales') }}</div>
        <div class="stat-value">{{ total|format_currency }}</div>
        <div class="stat-desc">{{ _('Last 7 days') }}</div>
    </div>
</div>
```

### Tables

```jinja
<table class="table table-sm">
    <thead>
        <tr>
            <th>{{ _('Date') }}</th>
            <th>{{ _('Business') }}</th>
            <th>{{ _('Status') }}</th>
        </tr>
    </thead>
    <tbody>
        {% for session in sessions %}
        <tr class="hover">
            <td>{{ session.opened_time|format_datetime }}</td>
            <td>{{ session.business.name }}</td>
            <td><span class="badge badge-{{ 'success' if session.status == 'CLOSED' else 'warning' }}">
                {{ session.status }}
            </span></td>
        </tr>
        {% endfor %}
    </tbody>
</table>
```

### Modals

```jinja
<!-- Trigger -->
<button onclick="delete_modal.showModal()" class="btn btn-error">
    {{ _('Delete') }}
</button>

<!-- Modal -->
<dialog id="delete_modal" class="modal">
    <div class="modal-box">
        <h3 class="font-bold text-lg">{{ _('Confirm Deletion') }}</h3>
        <p class="py-4">{{ _('Are you sure?') }}</p>
        <div class="modal-action">
            <form method="dialog">
                <button class="btn">{{ _('Cancel') }}</button>
            </form>
            <button hx-delete="/sessions/{{ session.id }}" 
                    class="btn btn-error">
                {{ _('Delete') }}
            </button>
        </div>
    </div>
</dialog>
```

## Form Handling

### Currency Input Pattern

```jinja
<label class="label">
    <span class="label-text">{{ _('Amount') }}</span>
</label>
<div class="relative">
    <span class="absolute left-3 top-3 text-base-content/60" aria-hidden="true">₲</span>
    <input type="text"
           name="amount"
           class="input input-bordered w-full pl-8 font-mono"
           placeholder="1.000.000"
           inputmode="decimal"
           data-currency-input
           autocomplete="off">
</div>
```

**JavaScript:**
```javascript
// File: static/js/currency-format.js
document.querySelectorAll('[data-currency-input]').forEach(input => {
    input.addEventListener('blur', function() {
        if (this.value) {
            const digits = this.value.replace(/\D/g, '');
            if (digits) {
                const num = parseInt(digits);
                this.value = num.toLocaleString('es-PY').replace(/,/g, '.');
            }
        }
    });
    
    input.addEventListener('input', function() {
        // Allow only digits and dots during input
        this.value = this.value.replace(/[^\d.]/g, '');
    });
});
```

### Form Validation

```jinja
<form hx-post="/sessions" class="space-y-4">
    <div>
        <label class="label">
            <span class="label-text">{{ _('Business') }}</span>
        </label>
        <select name="business_id" 
                class="select select-bordered" 
                required>
            <option value="">{{ _('Select...') }}</option>
            {% for business in businesses %}
            <option value="{{ business.id }}">{{ business.name }}</option>
            {% endfor %}
        </select>
    </div>
    
    <button type="submit" class="btn btn-primary">
        {{ _('Submit') }}
    </button>
</form>
```

## Internationalization (i18n)

### Translation Function

```python
# File: src/cashpilot/api/utils.py
from babel.support import Translations

def get_translation_function(locale: str):
    """Get translation function for locale."""
    try:
        translations = Translations.load('translations', [locale])
        return translations.gettext
    except:
        return lambda s: s  # Fallback
```

**Usage in Template:**
```jinja
<h1>{{ _('Dashboard') }}</h1>
<p>{{ _('Welcome back') }}, {{ current_user.display_name }}!</p>
```

### Extracting Translatable Strings

```bash
# File: Makefile
i18n-extract:
    docker compose exec app pybabel extract \
        -F babel.cfg \
        -o translations/messages.pot \
        /app/

i18n-update:
    docker compose exec app pybabel update \
        -i translations/messages.pot \
        -d translations \
        -l es_PY

i18n-compile:
    docker compose exec app pybabel compile -d translations
```

### Spanish Translations

```po
# File: translations/es_PY/LC_MESSAGES/messages.po
msgid "Dashboard"
msgstr "Panel de Control"

msgid "Create Session"
msgstr "Crear Sesión"

msgid "Welcome back"
msgstr "Bienvenido de nuevo"
```

## Mobile-Responsive Design

### Breakpoint Pattern

```jinja
<!-- Mobile: stacked, Desktop: 3 columns -->
<div class="grid grid-cols-1 md:grid-cols-3 gap-4">
    <div class="stat">...</div>
    <div class="stat">...</div>
    <div class="stat">...</div>
</div>

<!-- Mobile: hidden, Desktop: visible -->
<div class="hidden md:block">
    Desktop-only content
</div>

<!-- Mobile: visible, Desktop: hidden -->
<div class="block md:hidden">
    Mobile menu
</div>
```

### Mobile Navigation

```jinja
{# File: templates/partials/navbar.html #}
<nav class="navbar bg-base-100 shadow-md">
    <div class="flex-1">
        <!-- Mobile dropdown -->
        <div class="dropdown lg:hidden">
            <button class="btn btn-ghost btn-circle">
                <svg class="w-5 h-5">...</svg>
            </button>
            <ul class="dropdown-content menu">
                <li><a href="/">{{ _('Dashboard') }}</a></li>
                <li><a href="/businesses">{{ _('Businesses') }}</a></li>
            </ul>
        </div>
        
        <!-- Desktop menu -->
        <ul class="menu menu-horizontal hidden lg:flex">
            <li><a href="/">{{ _('Dashboard') }}</a></li>
            <li><a href="/businesses">{{ _('Businesses') }}</a></li>
        </ul>
    </div>
</nav>
```

## Template Helpers

### Custom Filters

```python
# File: src/cashpilot/api/utils.py
from jinja2 import Environment

def setup_template_filters(env: Environment):
    """Add custom template filters."""
    
    @env.filter('format_currency')
    def format_currency(amount):
        """Format amount as Guaraní currency."""
        if amount is None:
            return "₲ 0"
        return f"₲ {int(amount):,}".replace(",", ".")
    
    @env.filter('format_datetime')
    def format_datetime(dt):
        """Format datetime in Paraguay timezone."""
        if not dt:
            return ""
        local_dt = dt.astimezone(get_paraguay_tz())
        return local_dt.strftime("%d/%m/%Y %H:%M")
    
    @env.filter('format_date')
    def format_date(dt):
        """Format date only."""
        if not dt:
            return ""
        local_dt = dt.astimezone(get_paraguay_tz())
        return local_dt.strftime("%d/%m/%Y")
```

**Usage:**
```jinja
<span>{{ session.final_cash|format_currency }}</span>
<time>{{ session.opened_time|format_datetime }}</time>
```

## Windows 7 Compatibility

### CSS Variables Fallback

```javascript
// File: templates/base.html
(function() {
    var supportsCSSVars = window.CSS && CSS.supports && 
        CSS.supports('color', 'var(--test-var, red)');
    
    if (!supportsCSSVars) {
        var style = document.createElement('style');
        style.textContent = [
            '.btn-primary { background-color: #3b82f6 !important; }',
            '.input:focus { border-color: #3b82f6 !important; }'
        ].join('\n');
        document.head.appendChild(style);
    }
})();
```

### ES5 JavaScript Only

```javascript
// ❌ Bad: Arrow functions (ES6)
document.querySelectorAll('.btn').forEach(btn => {
    btn.addEventListener('click', () => console.log('clicked'));
});

// ✅ Good: Function expressions (ES5)
document.querySelectorAll('.btn').forEach(function(btn) {
    btn.addEventListener('click', function() {
        console.log('clicked');
    });
});
```

## Performance Optimization

### HTMX Caching

```jinja
<!-- Cache for 5 minutes -->
<div hx-get="/api/stats"
     hx-trigger="load"
     hx-swap="innerHTML"
     hx-headers='{"Cache-Control": "max-age=300"}'>
</div>
```

### Lazy Loading

```jinja
<!-- Load on scroll -->
<div hx-get="/sessions/page/2"
     hx-trigger="revealed"
     hx-swap="afterend">
    <div class="loading loading-spinner"></div>
</div>
```

### Image Optimization

```jinja
<img src="{{ url_for('static', path='images/logo.png') }}"
     alt="CashPilot Logo"
     loading="lazy"
     width="200"
     height="50">
```

## Testing Frontend

### Template Rendering Test

```python
# File: tests/test_templates.py
@pytest.mark.asyncio
async def test_dashboard_renders_sessions(
    client: AsyncClient,
    db_session: AsyncSession,
):
    """Test dashboard template renders session list."""
    business = await BusinessFactory.create(db_session)
    session = await CashSessionFactory.create(
        db_session,
        business_id=business.id,
    )
    
    response = await client.get("/")
    
    assert response.status_code == 200
    assert business.name in response.text
    assert str(session.id) in response.text
```

### HTMX Endpoint Test

```python
@pytest.mark.asyncio
async def test_htmx_table_update(
    client: AsyncClient,
    db_session: AsyncSession,
):
    """Test HTMX partial table update."""
    business = await BusinessFactory.create(db_session)
    
    response = await client.get(
        "/sessions/table",
        headers={"HX-Request": "true"}
    )
    
    assert response.status_code == 200
    assert business.name in response.text
```

## Best Practices

### 1. Server-Side Rendering First
Always render complete HTML on server. Use HTMX for enhancements.

### 2. Progressive Enhancement
Site should work without JavaScript. HTMX adds convenience.

### 3. Accessibility
- Use semantic HTML
- Add `aria-label` to icon buttons
- Keyboard navigation support

### 4. Mobile-First
Design for mobile, enhance for desktop with Tailwind breakpoints.

### 5. Translation Keys
- Keep keys short and descriptive
- Use `_('...')` for all user-facing text
- No keyword arguments in `_()` function

## Next Steps

- **Chapter 12 (Security)**: Authentication and session management
- **Chapter 13 (Testing)**: Frontend testing patterns
- **Chapter 14 (Development)**: Local development setup

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
