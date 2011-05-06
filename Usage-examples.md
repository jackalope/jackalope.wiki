# Load Balancing clustered jackrabbit backend

We have a project with 2 jackrabbit instances (clustered) and a nginx loadbalancer in front of them. All requests from one session should go to the same jackrabbit, to be saved upon Session::save(). We now do sticky sessions on the nginx, with the help of a custom header.

    $factory = new Jackalope\Factory();
    $transport =  $factory->get('Transport\Davex\Client', array($server));
    $transport->addDefaultHeader("X-Jackalope-Session: " . rand(0,1000));
    $repo = new \Jackalope\Repository($factory, null, $transport);

If you want to have unique sessions, you could do something more elaborate for the cookie, but for our use case, the important thing is just that all requests of one jackalope session go to the same jackrabbit backend.

NOTE: If you cluster jackrabbit, you should make sure clocks are in sync, as jackrabbit cluster sync relies on the system clock.

An extensive blog post on the topic is here:
http://blog.liip.ch/archive/2011/05/04/how-to-make-jackrabbit-globally-distributable-fail-safe-and-scalable-in-one-go.html