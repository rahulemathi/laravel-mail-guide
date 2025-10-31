# 📬 Laravel Mail System Guide

Learn how to send emails in Laravel, build a UI to trigger them, and automate notifications for your app or startup.

---

## 🛠️ 1. Setup & Configuration

### Install Mail Driver (if needed)
Laravel supports multiple drivers: SMTP, Mailgun, Postmark, etc.

Update `.env`:
```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=hello@example.com
MAIL_FROM_NAME="${APP_NAME}"
```

Then run:
```bash
php artisan config:cache
```

---

## ✉️ 2. Create a Mailable Class

```bash
php artisan make:mail OrderShipped
```

This creates `app/Mail/OrderShipped.php`.

### Example:
```php
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    public $order;

    public function __construct($order)
    {
        $this->order = $order;
    }

    public function build()
    {
        return $this->subject('Your Order Has Shipped!')
                    ->view('emails.order-shipped');
    }
}
```

---

## 🧾 3. Create the Email View (UI)

Create `resources/views/emails/order-shipped.blade.php`:

```blade
<h1>Hi {{ $order->user->name }},</h1>
<p>Your order #{{ $order->id }} has been shipped!</p>
<p>Track it <a href="{{ $order->tracking_url }}">here</a>.</p>
```

You can style this with Tailwind or inline CSS for better email compatibility.

---

## 🚀 4. Sending the Email

### From Controller or Livewire Component:
```php
use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;

Mail::to($order->user->email)->send(new OrderShipped($order));
```

### From Command or Job:
```php
Mail::to($user->email)->send(new WelcomeEmail($user));
```

---

## 🧩 5. UI Trigger with Livewire

Create a Livewire component `SendEmailButton`:

```bash
php artisan make:livewire SendEmailButton
```

### Component Class:
```php
use Livewire\Component;
use Illuminate\Support\Facades\Mail;
use App\Mail\OrderShipped;

class SendEmailButton extends Component
{
    public $order;

    public function sendEmail()
    {
        Mail::to($this->order->user->email)->send(new OrderShipped($this->order));
        session()->flash('message', 'Email sent!');
    }

    public function render()
    {
        return view('livewire.send-email-button');
    }
}
```

### Blade View:
```blade
<div>
    <button wire:click="sendEmail" class="btn btn-primary">Send Email</button>
    @if (session()->has('message'))
        <div class="alert alert-success">{{ session('message') }}</div>
    @endif
</div>
```

---

## 🔁 6. Automating Emails

### Option A: Use Laravel Events
Trigger emails when events occur (e.g., OrderShipped event).

```php
Event::listen(OrderShipped::class, function ($event) {
    Mail::to($event->order->user->email)->send(new OrderShipped($event->order));
});
```

### Option B: Use Queued Jobs
Make your mailable class implement `ShouldQueue`:

```php
class OrderShipped extends Mailable implements ShouldQueue
```

Then configure queue in `.env` and run:
```bash
php artisan queue:work
```

### Option C: Scheduled Emails
Use Laravel Scheduler in `App\Console\Kernel.php`:

```php
protected function schedule(Schedule $schedule)
{
    $schedule->call(function () {
        $users = User::where('subscribed', true)->get();
        foreach ($users as $user) {
            Mail::to($user->email)->send(new WeeklyNewsletter($user));
        }
    })->weekly();
}
```

Run scheduler via cron:
```bash
* * * * * php /path-to-your-project/artisan schedule:run >> /dev/null 2>&1
```

---

## 🧪 7. Testing Mail

Use Mailtrap or log driver for testing:

```env
MAIL_MAILER=log
```

Then check `storage/logs/laravel.log`.

---

## 🧰 8. Tools & Packages

- [Laravel Mail Preview](https://github.com/themsaid/laravel-mail-preview)
- [Mailcoach](https://mailcoach.app/)
- [Laravel Notifications](https://laravel.com/docs/notifications)

---

## 🧠 Where to Use Laravel Mail

- Order confirmations
- Password resets
- Welcome emails
- Weekly newsletters
- Admin alerts
- Abandoned cart reminders

---

## ✅ Summary

| Feature            | How to Use                            |
|--------------------|----------------------------------------|
| Setup              | `.env` + `config/mail.php`             |
| Create Mailable    | `php artisan make:mail`                |
| Email UI           | Blade view with dynamic data           |
| Trigger Email      | `Mail::to()->send()`                   |
| Automate           | Events, Jobs, Scheduler                |
| Test               | Log driver or Mailtrap                 |


---
Awesome! Here's a sample Laravel project structure tailored for your gift shop startup, with Livewire UI and automated email workflows baked in. You can adapt this to any client project or internal tool.

---

# 🧱 Laravel Email Automation Project Structure

This scaffold includes:

- Livewire UI to trigger emails
- Mailable classes with Blade views
- Queued jobs for async delivery
- Scheduler for weekly newsletters
- Event-driven notifications

---

## 📁 Folder Structure

```
giftshop-mailer/
├── app/
│   ├── Http/
│   │   └── Livewire/
│   │       └── SendEmailButton.php
│   ├── Mail/
│   │   ├── OrderShipped.php
│   │   └── WeeklyNewsletter.php
│   ├── Models/
│   │   └── Order.php
│   └── Console/
│       └── Kernel.php
├── resources/
│   └── views/
│       ├── emails/
│       │   ├── order-shipped.blade.php
│       │   └── weekly-newsletter.blade.php
│       └── livewire/
│           └── send-email-button.blade.php
├── routes/
│   └── web.php
├── .env
└── composer.json
```

---

## 🧪 Sample Code Snippets

### `OrderShipped.php` (Mailable)
```php
class OrderShipped extends Mailable implements ShouldQueue
{
    public $order;
    public function __construct($order) { $this->order = $order; }
    public function build() {
        return $this->subject('Your Order Has Shipped')
                    ->view('emails.order-shipped');
    }
}
```

### `order-shipped.blade.php`
```blade
<h2>Hi {{ $order->user->name }},</h2>
<p>Your order #{{ $order->id }} is on its way!</p>
```

### `SendEmailButton.php` (Livewire)
```php
class SendEmailButton extends Component
{
    public $order;
    public function sendEmail() {
        Mail::to($this->order->user->email)->send(new OrderShipped($this->order));
    }
    public function render() {
        return view('livewire.send-email-button');
    }
}
```

### `Kernel.php` (Scheduler)
```php
protected function schedule(Schedule $schedule)
{
    $schedule->call(function () {
        $users = User::where('subscribed', true)->get();
        foreach ($users as $user) {
            Mail::to($user->email)->send(new WeeklyNewsletter($user));
        }
    })->weekly();
}
```

---

## 🧠 Bonus Tips

- Use `MAIL_MAILER=log` during development to avoid sending real emails.
- Add `ShouldQueue` to mailables for async delivery.
- Use Livewire flash messages to confirm email status.
- Schedule abandoned cart reminders with `->dailyAt('10:00')`.

---

Would you like me to turn this into a downloadable starter repo or add a dashboard UI with email history and status tracking?
