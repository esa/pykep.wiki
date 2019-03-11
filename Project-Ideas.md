![](http://www.esa.int/gsp/ACT/images/projects/mad_home.jpg)

# Multi-objective trajectory optimization for GTOP

The [GTOP](http://www.esa.int/gsp/ACT/projects/gtop/gtop.html) database (Global trajectory optimization Problem database) was established by the Advanced Concepts Team (ACT) with the goal in mind to provide ongoing challenges for trajectory optimization. Given an easy interface to selected mission concepts, participants could search and submit solutions which were ranked according to their accumulative Delta-V. The GTOP database inspired researchers from Europe and above to improve their algorithms for getting a place in the leaderboard, but has been discontinued as the necessary software has no longer be maintained.

The long term goal of the ACT is to re-establish the GTOP as a modern online portal, which will enable users to publish trajectory problems and solutions online, further increasing collaboration, competition and open exchange.

Pykep (and the related [pagmo](https://esa.github.io/pagmo2/) open source project) are the key enablers for this portal. The goal of this project is to make pykep ready to handle the new GTOP trajectory problems, i.e. functionality that allows a reliable verification and ranking of submitted solution. This includes new methods in multi-objective optimization, to allow ranking trajectories not only by their Delta-V, but also by other performance criteria (i.e. time of flight, maximum thrust impulse) along multiple dimensions. Constructing the set of optimal trade-offs ("Pareto-front") is of mayor importance in mission design, as it allows to select fly-by sequences or deep space maneuvers, i.e.:

Märtens, Marcus, and Dario Izzo. "[The asynchronous island model and NSGA-II: study of a new migration operator and its performance.](https://www.esa.int/gsp/ACT/doc/AI/pub/ACT-RPR-AI-2013-nsgaii_island_model.pdf)
" Proceedings of the 15th annual conference on Genetic and evolutionary computation. ACM, 2013.

Consequently, performance evaluation metrics from the field of multi-objective optimization need to be accessible. These may include

* [(inverse) Generational distance](https://link.springer.com/chapter/10.1007/978-3-319-15892-1_8)
* [Epsilon-dominance](http://www.cs.bham.ac.uk/~wbl/biblio/gecco2008/docs/p641.pdf)
* [Hypervolume](http://www.esa.int/gsp/ACT/doc/INF/pub/ACT-RPR-INF-2014-PPSN-hypervolume.pdf)
* [R2-indicator](https://hal.inria.fr/file/index/docid/722060/filename/pap486s1-brockhoffAuthorVersion.pdf)

Furthermore, several evolutionary multi-objective optimization algorithms suitable for trajectory optimization need to be available via the pagmo interface, i.e.:

* SPEA-2
* IBEA
* Multi-objective PSO (MOPSO)

While the implementation of this functionality is a precondition for the establishment of the GTOP portal, pykep will benefit from a stronger interface to [pagmo](https://esa.github.io/pagmo2/) to provide a multi-dimensional and more detailed view on trajectories.

The performance of the multi-objective enhancements will be tested on a mission concept that will be documented and added as one or more examples to the list of advanced research topics to the [pykep documentation](https://esa.github.io/pykep/examples/index.html).