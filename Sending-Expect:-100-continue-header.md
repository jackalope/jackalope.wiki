If you want to re-enable the ``Expect: 100-continue`` header on PUT and POST requests (something curl would do by default but jackalope-jackrabbit disables to avoid issues with loadbalancers/proxies), do the following:


    $parameters['jackalope.jackrabbit_expect'] = true;
    ... your other parameters
    $repository = \Jackalope\RepositoryFactoryJackrabbit::getRepository($parameters);


Jackrabbit supports the 100-continue just fine, but your proxy may not. Please test (if it doesn't support, you'll see a 2 second delay on PUT and POST and similar requests)

See http://groups.google.com/group/jackalope-dev/browse_thread/thread/217662beecac3b6 for the discussion on the mailinglist.