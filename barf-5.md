```
date: 2016-07-21
type: barf
title: barf 5 - minimum viable product
author: @mcburton
```

**Disclaimer**: Barfs are literally a barfing of ideas on the page. These are not design documents and they will contradict themselves because they are thinking through writing.

The purpose of this barf is to think through the design of a minimally functional, minimally viable, and least effort version of Digits. I want to remove as many complex dependencies as possible so that we can push something to the internet and share it with others. I think, many of the components I listed in [[barf 4]], such as Docker-swarm and GitLab, aren't necessary until we begin to scale up and automate the system. If we focus on just the Pittsburgh Digits, we can probably get by with a`digits-proxy` container, a container for pgh-digit-0, and maybe a intermediary container (or containers) serving as `digits-pub` and `pgh-digits-pub`. I have a strong desire to compartmentalize all of the components of the system into separate Docker containers, following the spirit of the [best practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#/run-only-one-process-per-container).  

Pittsburgh Digits is the Minimum Viable Product, this means we need something living at http://pgh.digits.pub. We don't need anything at http://digits.pub or http://digits.hosting. I think http://digits.pub should re-direct to http://pgh.digits.pub (http://digits.hosting can remain a static placeholder on GitHub). This means we need something living at http://pgh.digits.pub and something to route requests to the appropriate places. Finally, we will need an image for each individual Digit.

We can get SSL certificates from https://letsencrypt.org/

So, for a MVP I think we need the following Docker images:

- `digits-proxy` - This is the entry point to the system and routes incoming requests to the appropriate Docker container. This is an nginx image (either Ubuntu or Alpine) with a configuration file managed alongside the Dockerfile (and COPY/ADDed at build time). For the MVP we will use the [official nginx build](https://hub.docker.com/_/nginx/). The [configurable-http-proxy](https://github.com/jupyterhub/configurable-http-proxy) from Project Jupyter might be a better fit eventually, it has an easy REST api for updating the routing table.

- `pgh-digits-pub` - This is an nginx server hosting http://pgh.digits.pub. The landing page will include information about Pittsburgh Digits and links to the individual digits. This will be a static page listing all the Digits associated with Pittsburgh Digits.

- `pgh-digit-0` - This is the first Digit, the manifesto. We need to figure out the content and form for this Digit.


![How the three images connect together the MVP](mvp-architecture.png)

The diagram above shows how three Docker containers constitute the minimum viable product.
