If you want to send the 
Expect: 100-continue
header on PUT and POST requests (something curl does by default, but may not be liked by some loadbalancers/proxies), do the following:

```php
$factory = new Jackalope\Factory();
$transport =  $factory->get('Transport\Davex\Client', array($server));
$transport->sendExpect();
$repo = new \Jackalope\Repository($factory, null, $transport);
```

Jackrabbit supports that just fine, your proxy may not, please test (if it doesn't support, you'll see a 2 second delay on PUT and POST and similar requests)

See http://groups.google.com/group/jackalope-dev/browse_thread/thread/217662beecac3b6 for the discussion on the mailinglist.