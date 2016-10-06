Quản lí email template dễ dàng hơn
```
$user   = get_user_by('ID', 1);
Mail::send('emails.reminder', ['user' => $user], function ($m) use ($user)
    $m->from('hello@vicoders.com', 'Your Application');

    $m->to($user->user_email)->subject('Your Reminder!');
});
```