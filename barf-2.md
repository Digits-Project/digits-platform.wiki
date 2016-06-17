```
date: 2016-06-17
type: barf
title: Barf 2 - Domain and URL design
author: @mcburton
```

**DISCLAIMER**: Barfs are *literally* a barfing of ideas onto the page. These are not design documents and they will contradict themselves because they are *thinking through writing*. 


So in our last meeting there was rough consensus around the domain and URL design for the various parts of the Digits infrastructure. The *Digits Platform* is actually made of two separate but intertwined platforms, `digits.pub` and `digits.hosting.` This document captures my thoughts about the design of *indentifiers* for the platform, for the overlay journals (I am not sure I'm happy calling them overlay journals, I think they need a new name), and for individual digits. My process for thinking about the infrastructure *begins* with the identifiers and then implements from there.

For the purposes of explanation I am going to talk about the Digits Platform from the *inside out*. I think this might make it a bit easier to understand all the components of the infrastructure. Remember, for the purposes of this document I'm focusing on the domains and URLS, the *identifiers* and not getting bogged down by implementation details.

`pgh.digits.pub/0` - This is the globally unique identifier for the first Pittsburgh Digit. It is a complex, multi-modal unit of scholarship that leverages the affordances of the *Digits Platform* to express a manifesto about multi-modal scholarship. How meta. Subsequent *Pittsburgh Digits* will have the following URLs: `pgh.digits.pub/1`, `pgh.digits.pub/2`, etc. 

`pgh.digits.pub` - This is the globally unique identifier for the first overlay journal (not loving this term), *Pittsburgh Digits*, that is, a testbed for the entire platform. *Pittsburgh Digits* is akin to the [Stanford Literary Lab Pamphlets](https://litlab.stanford.edu/pamphlets/), they are scholarly works 

`<sub-domain>.digits.pub/<digit-identifiers>` - Each overlay journal will be identified by `<sub-domain>` and the digits they highlight in `<digit-identifiers>`. Overlays can they determine the URL scheme for how they want to structure their publications, they control everything in `<digit-identifiers>`.  If the group or person controlling the overlay journal wants to use `/0`, `/1`, like `pgh.digits.pub` they are free to do so, but it could be something like `<subdomain>.digits.pub/volume/1/issue/1/` or `<subdomain>.digits.pub/mcburton/herp-derp/`. The Digits Platform is (at this time) agnostic. This could chance if we decide to standardize the process of creating and managing an overlay journal. Note: Overlays are essentially just mappings between their custom identifiers and the internal, automatically generated identifiers of `digits.hosting`.

`digits.pub` - This is the entry point to the various overlay journals that bring together Digits hosted on `digits.hosting`. These overlays assemble Digits together into coherent and meaningful groupings, such as the Pittsburgh Digits. `digits.pub` would simply be a listing of the overlays and provide information about establishing a partnership with the Digits Project to create your own overlay (perhaps eventually overlays will be self-service). Question: is "overlay" the right term? It feels a bit clinical.

`digits.hosting` - This is the underlying infrastructure that hosts and manages the various Digits and the overlay journals. One can think of `digits.hosting` as a cross between [arXiv](http://arxiv.org/) and a cloud provider like [Amazon Web Services](https://aws.amazon.com/). `digits.hosting` provides the infrastructure to host a Digit (like AWS) and provides stewardship of Digits (like arXive). Digits, as a multi-modal genre of scholarship are much more expressive than a PDF (which is all that arXive supports). However, Digits have some *house styles*, meaning there are some constraints on what kinds of expressions will be supported by `digits.hosting` (unlike AWS). 

`digits.hosting/<generated-identifier>` - Every Digit in the platform gets its own unique identifier within the system, perhaps just simply `digits.hosting/1` or `digits.hosting/b3LG3g` (we need to think about how meaningful we want these to be). These are internal identifiers and ways of distinguishing Digits within the `digits.hosting` namespace. Overlay journals then become systems for mapping domain specific and meaningful identifiers to the Digits expressed in `digits.hosting`. 


I think the next step is to buy some domains.
