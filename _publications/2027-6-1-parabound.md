---
title: "ParaBound: Cardinality Estimation with Provable Guarantees for Parameterized Queries"
collection: publications
permalink: /publication/2027-6-1-parabound
excerpt: 'ParaBound is the first pessimistic cardinality estimator for parameterized queries, precomputing a coreset of bound formulas so that estimates at runtime are up to 3 orders of magnitude faster than LpBound and CorrBound.'
date: 2027-6-1
venue: 'PACMMOD (SIGMOD) 2027'
authors: ['C. Mayer', 'H. Zhang', 'M. Abo Khamis', 'K. Deeds', 'D. Olteanu', 'D. Suciu']
citation: 'Mayer, C., Zhang, H., Abo Khamis, M., Deeds, K., Olteanu, D., &amp; Suciu, D. (2027). ParaBound: Cardinality Estimation with Provable Guarantees for Parameterized Queries. Proceedings of the ACM on Management of Data, 5(1).'
---
ParaBound is the first pessimistic cardinality estimator for parameterized queries. Rather than solving a linear program per subquery like LpBound and CorrBound, it precomputes a coreset of cardinality upper bound formulas parameterized by runtime data statistics, then evaluates them at query time. ParaBound is up to 3 orders of magnitude faster than LpBound and CorrBound while producing nearly identical estimates, and its estimates lead to up to 13.6x faster query plans when injected into Postgres.

Recommended citation: Mayer, C., Zhang, H., Abo Khamis, M., Deeds, K., Olteanu, D., & Suciu, D. (2027). ParaBound: Cardinality Estimation with Provable Guarantees for Parameterized Queries. Proceedings of the ACM on Management of Data, 5(1).
