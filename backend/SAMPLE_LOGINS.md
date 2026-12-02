# Sample logins (local development only)

**The sample accounts below don't exist until you create them.** The seeders only create the
Super Administrator, so run the [script](#create-the-sample-accounts) first. Never run it in
production: the password is public.

| Portal | URL |
|---|---|
| Staff | `http://localhost:3000/staff/login` |
| Customer | `http://localhost:3000/login` |

Staff accounts only work on the staff portal, and customer accounts only on the customer portal.

## Sample accounts

Every sample account uses the password `Secret-Passw0rd!`.

| Role | Email | Portal | 2FA code needed |
|---|---|---|---|
| Administrator | `admin@precious.test` | Staff | Yes |
| Hotel Manager | `manager@precious.test` | Staff | No |
| Receptionist | `reception@precious.test` | Staff | No |
| Accountant | `accountant@precious.test` | Staff | No |
| Waiter | `waiter@precious.test` | Staff | No |
| Service Agent | `service@precious.test` | Staff | No |
| Bartender | `bartender@precious.test` | Staff | No |
| Inventory Manager | `inventory@precious.test` | Staff | No |
| Auditor | `auditor@precious.test` | Staff | No |
| Customer | `customer@precious.test` | Customer | No |

**2FA:** the Super Administrator and Administrator roles always need a 6-digit emailed code. The
local `.env` has `MAIL_MAILER=smtp` pointing at Mailtrap, so look for the code in the Mailtrap
inbox. It only appears in `storage/logs/laravel.log` if you switch to `MAIL_MAILER=log`.

## Create the sample accounts

From `backend/`, run `php artisan tinker` and paste this in. It's safe to run again: it resets
these accounts to the values below and doesn't touch any others.

```php
foreach ([
    'Administrator' => 'admin',
    'Hotel Manager' => 'manager',
    'Receptionist' => 'reception',
    'Accountant' => 'accountant',
    'Waiter' => 'waiter',
    'Service Agent' => 'service',
    'Bartender' => 'bartender',
    'Inventory Manager' => 'inventory',
    'Auditor' => 'auditor',
    'Customer' => 'customer',
] as $role => $name) {
    $user = App\Models\User::updateOrCreate(['email' => "{$name}@precious.test"], [
        'name' => "Sample {$role}",
        'password' => 'Secret-Passw0rd!',
        'type' => $role === 'Customer' ? App\Enums\UserType::Customer : App\Enums\UserType::Staff,
        'status' => App\Enums\UserStatus::Active,
        'must_change_password' => false,
        'email_verified_at' => now(),
    ]);
    $user->syncRoles([$role]);
}
```

## Accounts already in the local database

These were in the local database on 2026-11-01. Passwords are stored hashed, so they can't be
listed here.

| Email | Role(s) | 2FA code needed |
|---|---|---|
| `admin@example.com` | Super Administrator | Yes |
| `manager@gmail.com` | Hotel Manager, Inventory Manager | No |
| `man@gmail.com` | Waiter | No |
| `barman@gmail.com` | Bartender | No |

`admin@example.com` was seeded from `SUPER_ADMIN_EMAIL` and `SUPER_ADMIN_PASSWORD`. It no longer
has to change its password at first login, so the password was probably already changed and the
`.env` value may not work.
