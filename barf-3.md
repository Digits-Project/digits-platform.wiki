---
date: 2016-07-12
type: barf
title: barf 3 - stewardship
author: @mcburton
---

**DISCLAIMER**: Barfs are *literally* a barfing of ideas on the page. These are not design documents and they will contradict themselves because they are thinking through writing.

One of the explicitly articulated goals of the Digits project is to provide a platform for the stewardship of digital scholarship.

I recently had a conversation with [Andrew Odewahn](https://twitter.com/odewahn) about the digits project and he brought up

**Data as document vs. data as flow** - One of the big challenges in the maintenance and stewardship of database driven scholarly project, such as [Infinite Ulysses](http://www.infiniteulysses.com/), is the problem of maintaining the underlying database. Docker and Git do not provide much help in this regard. It is possible to run the database inside a container, but as soon as it shuts down all the data are lost. For database driven scholarly project where there are often modifications to the database (like members adding annotations to Ulysses) the underlying scholarly object, the underlying *data*, are in flux. This is data as a *flow*. Data as a flow is distinct from scholarship, particularly data-driven scholarship, were the underlying data is collected, cleaned, prepared, and analyzed. Once the work has been written up, the data do not (necessarily) change. If there are changes, they can be encapsulated in a meaningful and significant event, much like a commit to a git repository, which can be documented and various decision can be made about if the difference (the change) makes a difference (i.e. bug fix vs. new analysis warranting a new identity for the publication).  

  

**Preservation metadata in Docker image labels**

**Maintenance**
 