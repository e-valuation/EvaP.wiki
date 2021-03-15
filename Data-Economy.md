Several efforts have been made to reduce the amount of data that EvaP stores and that is visible to users. Among those:

Data creation
* Rating answers are stored in an aggregated format and not individually ([#584](https://github.com/fsr-de/EvaP/pull/584)), so apart from the first voter (see [#1335](https://github.com/fsr-de/EvaP/issues/1335)), there are no sequential IDs that help grouping the answers by voter.
* Comments have random IDs ([#1002](https://github.com/fsr-de/EvaP/pull/1002)), otherwise the usually sequential IDs would enable grouping comments by voter.
* Random IDs have also been applied to rating answers ([#1341](https://github.com/fsr-de/EvaP/pull/1341)), since it was previously possible to reconstruct the votes of the first couple voters (see [#1335](https://github.com/fsr-de/EvaP/issues/1335) for an explanation)
* Comments and Rating Answers are re-ordered by their random ID. Otherwise, insertion order could have been deduced. ([#1335](https://github.com/fsr-de/EvaP/issues/1335) and [wiki page on installing](https://github.com/e-valuation/EvaP/wiki/Installation#database-clustering))
* Insertion order could also have been deduced by inspecting transaction IDs ([`xmin`](https://www.postgresql.org/docs/9.1/ddl-system-columns.html)) of tuples (see [#1384](https://github.com/e-valuation/EvaP/issues/1384)). In [#1549](https://github.com/e-valuation/EvaP/pull/1549), we added code that always updates all critical tuples to make sure they have the same `xmin`. We regularly run `VACUUM` and `CLUSTER` on the database to ensure that dead tuples are eliminated (see [wiki page on installing](https://github.com/e-valuation/EvaP/wiki/Installation#database-clustering)). At the moment, we don't intend any further efforts to actually overwrite the memory or any backups or copies that might have been made.

Data deletion
* Participations can be archived ([#505](https://github.com/fsr-de/EvaP/pull/505)), enabling participants to be deleted (bulk deletion: [#749](https://github.com/fsr-de/EvaP/pull/749))
* Grade documents can be deleted in bulk for a semester ([#1219](https://github.com/fsr-de/EvaP/pull/1219))
* Results can be archived ([#1219](https://github.com/fsr-de/EvaP/pull/1219)), making them invisible for all users except managers and the respective contributors
* When evaluation results are published, text answers that do not meet the threshold for publishing and hidden textanswers are deleted (#1188 [(1)](https://github.com/fsr-de/EvaP/pull/1188/commits/132428255d3a8b70f9d329b87bec0345f998509b#diff-293b09da50fa9fc3f6f832c04020b4c9R419) [(2)](https://github.com/fsr-de/EvaP/pull/1188/commits/72a1f3f5a0999c428870f954b1a83277a83f10c0)).
* The first voter of an evaluation can decide whether they want their text answers to be kept instead of deleted in case they remain the only voter ([diff in pr](https://github.com/e-valuation/EvaP/pull/1188/commits/5138b8599427be379242eb38f37710fd23be75f7#diff-8428cbf7196d5ea3af0a2d1ba803a42f924156e06765c285dd5c56e16d2c6f81R57))

Data visibility
* The user group with the most rights (managers) can be kept very small by the introduction of a second group (reviewers), which can assist managers with reviewing comments ([#920](https://github.com/fsr-de/EvaP/pull/920), [#1230](https://github.com/fsr-de/EvaP/pull/1230)). Reviewers have limited edit rights and cannot see user profiles and archived results.
* Users have to explicitly enable the "Staff mode" to use their additional viewing and editing rights ([#1109](https://github.com/fsr-de/EvaP/pull/1109))
* External users can only see their own courses ([#1085](https://github.com/fsr-de/EvaP/pull/1085))
* Courses marked as private can only be seen by their contributors, participants, and staff users ([#807](https://github.com/fsr-de/EvaP/pull/807))
* Results are shown to different user groups only when certain thresholds are met, see [[Publishing-Results]]

Transparency
* On the voting page, next to each text fields, students are told who will be able to see their answer ([#1133](https://github.com/e-valuation/EvaP/issues/1133))

Passwords
* We changed to OpenID from Kerberos for authentication, this way our server doesn't handle passwords anymore ([#1366](https://github.com/e-valuation/EvaP/pull/1366)).

Out of our reach
* The underlying storage technology (especially on a virtual server) might keep copies or old versions of our database that can be used maliciously. We do not mitigate that in any way.