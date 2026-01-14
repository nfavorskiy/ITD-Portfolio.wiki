This page documents the key security features and innovations present in the ITD-Portfolio project, including implementation details and code snippets.

***

### 1. Custom Security Headers Middleware
**Purpose:**
Adds HTTP security headers to mitigate attacks such as XSS, clickjacking, and enforces secure connections.

**Implementation:**
Create a middleware in `SecurityHeaders.php`:

```php
public function handle($request, Closure $next)
{
    $response->headers->set('X-Content-Type-Options', 'nosniff');
    $response->headers->set('X-Frame-Options', 'SAMEORIGIN');
    $response->headers->set('X-XSS-Protection', '1; mode=block');
    $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
    $response->headers->set('Content-Security-Policy', $this->buildCspPolicy($nonce));
    // Add more headers as needed
    return $response;
}
```

**Setup:**
Register the middleware in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        \App\Http\Middleware\SecurityHeaders::class,
    ]);
})
```

***

### 2. SQL Injection Protection
**Purpose:**
Safeguard against SQL injection attacks.

**Implementation:**
Laravel's Eloquent ORM automatically parameterizes queries, preventing SQL injection.
Example test in `PostSqlInjectionTest.php`:

```php
public function test_post_sql_injection()
{
    $maliciousInput = "'; DROP TABLE posts; --";
    $response = $this->post('/posts', ['title' => $maliciousInput, ...]);
    $response->assertStatus(422); // or appropriate error
    $this->assertDatabaseHas('posts', ['title' => $maliciousInput]);
}
```

**Setup:**
Run tests using Pest or PHPUnit.

***

### 3. Authentication & Authorization Policies
**Purpose:**
Policies enforce fine-grained access control, reducing risks of privilege escalation.

**Implementation:**
Example from `PostPolicy.php`:

```php
public function update(User $user, Post $post)
{
    return $user->id === $post->user_id;
}
```

**Setup:**
Register policies in `AppServiceProvider.php` and use them in controllers.

***

### 4. Unique Usernames
**Purpose:**
Unique usernames prevent impersonation.

**Implementation:**
Migration for unique usernames in `make_user_names_unique.php`:

```php
$table->string('name')->unique();
```

***

### 5. HTTPS Enforcement in Production
**Purpose:**
Ensures all traffic in production uses HTTPS, protecting data in transit.

**Implementation:**
In `AppServiceProvider.php`:

```php
if (config('app.env') === 'production') {
    URL::forceRootUrl(config('app.url'));
    URL::forceScheme('https');
}
```

***

### 6. Content Security Policy (CSP) Nonces
**Purpose:**
Helps mitigate XSS attacks by allowing only scripts with a valid nonce to execute.

**Implementation:**
A secure nonce is generated for every request and made available to all views in `SecurityHeaders.php`:

```php
// Generate a nonce at the start of the request
$nonce = bin2hex(random_bytes(16));
$request->attributes->set('cspNonce', $nonce);

// Share the nonce with all views
view()->share('cspNonce', $nonce);
```

Nonces are used to securely allow inline <script> (and optionally <style>) tags to run when a strict Content Security Policy (CSP) is enabled.

Example in `resources/views/layouts/app.blade.php`:

```php
<script nonce="{{ $cspNonce }}">
document.addEventListener('DOMContentLoaded', function() {
    [
        'login-notification',
        'post-created-notification',
        'post-updated-notification',
        'post-deleted-notification',
        'post-not-found-notification',
        'account-deleted-notification',
        'email-verified-notification',
        'password-updated-notification',
    ].forEach(function(id) {
        const notification = document.getElementById(id);
        if (notification) {
            setTimeout(function() {
                notification.classList.remove('show');
                setTimeout(function() {
                    notification.remove();
                }, 150);
            }, 3000);
        }
    });
});
</script>
```

