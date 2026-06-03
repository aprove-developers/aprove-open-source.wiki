![AProVE](/Images/aprove_logo_new.png)
=========

What is the goal of AProVE, and how does it work? The main idea behind AProVE and the research we are working on at the 'Programming Languages and Verification' chair at RWTH Aachen University is explained in the following short introductory video.

[<img src="Images/AProVE_Youtube.png" alt="Proof Structure" width="500" />](http://www.youtube.com/watch?v=-OrJi9DeKOg "LuFG i2 Presentation 2020")

Quick Start Guide
-----------------

Here you can find a quick guide that describes how to set up the AProVE development environment. 
Please follow the steps carefully to ensure a working configuration.

-   [Setting up the Environment](./Setting-up-the-Environment "wikilink")

Learning the structure of AProVE
--------------------------------

The following pages provides an overview of how AProVE works internally.
Please read all of the pages carefully before working on new features to understand where and how to implement new stuff.

-   [Understanding AProVE: The Overall Structure](./UnderstandingAprove "wikilink")
-   [Understanding AProVE: Problems](./UnderstandingProblems "wikilink")
-   [Understanding AProVE: Processors](./UnderstandingProcessors "wikilink")
-   [Understanding AProVE: Proofs](./UnderstandingProofs "wikilink")
-   [Understanding AProVE: Strategy Evaluation and 'the Machine'](./UnderstandingTheMachine "wikilink")
-   [Understanding AProVE: SMT Solving](./UnderstandingSMT "wikilink")
-   [Understanding AProVE: Languages](./UnderstandingLanguages "wikilink")
-   [Understanding AProVE: Project Layout](./Project-Layout "wikilink")
-   [Understanding AProVE: Ant build file](./Ant-build-file "wikilink")
-   [Understanding AProVE: Sources of Nondeterminism in AProVE](./Sources-of-Nondeterminism-in-AProVE "wikilink")
-   [Understanding AProVE: Abortions and Timers](./UnderstandingAbortionsAndTimers "wikilink")
-   [Understanding AProVE: The Immutables Library](./Immutables "wikilink")

Using AProVE
-----------

-   [Using AProVE from the Command Line](./Using-the-CLI "wikilink")
-   [Using the AProVE Programmatic API](./Using-the-API "wikilink")
-   [Using the JSON Server](./Using-the-JSON-Server "wikilink")
-   [Benchmarking](./Benchmarking "wikilink")
-   [Benchmark Worker (persistent JVM)](./Benchmark-Worker "wikilink")

Coding Conventions and Tips for Development
-------------------------------------------

Please have a look at the code conventions for AProVE before creating a pull request.
You can also find some interesting tips and pitfalls you should avoid when working on AProVE.

-   [Code Conventions](./Code-Conventions "wikilink")
-   [AProVE Utilities](./AProVE-Utilites "wikilink")
-   [Hints and Pitfalls](./Hints "wikilink")

Competitions where AProVE participates
---------------------------------------

-   [Termination Competition](https://termination-portal.org/wiki/Termination_Competition)

    Content: termination and complexity analysis of programs written in Java, C, Haskell, Prolog, many variants of term rewrite systems, and many variants of integer transition systems.

    Benchmark Set: The competition runs on the termination problem database ([TPDB](https://termination-portal.org/wiki/TPDB)).

-   [Confluence Competition](https://project-coco.uibk.ac.at/)

    Content: confluence, reachability, and related analysis of programs written in different variants of term rewrite systems.

    Benchmark Set: The competition runs on the ARI-COPS database ([ARI-COPS](https://ari-cops.uibk.ac.at/)).

-   [Software Verification Competition](https://sv-comp.sosy-lab.org/)

    Content: termination, memory safety, reachability, and similar analysis of programs written in C.

    Benchmark Set: The competitions runs on the termination problem database ([SV-Benchmarks](https://gitlab.com/sosy-lab/benchmarking/sv-benchmarks)).
    
Miscellaneous
-------------

-   [The Theorem Prover Hidden Within AProVE](./Theorem-Prover "wikilink")

