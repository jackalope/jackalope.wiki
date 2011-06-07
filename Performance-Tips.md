# Avoid the first PROPFIND on each session

Jackalope does a PROPFIND everytime you start a new Session. This first PROPFIND only checks, if the repository exists. Nice for debugging and developing, waste of time in production.

As the JCR specs expect an exception on $repository->login() if the repository/workspace doesn't exist, we can't just remove it. But we made it optional. Do this

    $cred = new \PHPCR\SimpleCredentials($user, $pass);
    $factory = new Jackalope\Factory();
    $transport =  $factory->get('Transport\Davex\Client', array($server));
    $transport->setCheckLoginOnServer(false);
    $repo = new \Jackalope\Repository($factory, null, $transport);

and that PROPFIND goes away. If the workspace/repo doesn't exist, you will get a proper error later.
