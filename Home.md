Bugs:
1. Query paramters don't work. This happens for almost the same reason as the local tlds problem. The return value for isValidQuery is negated when it shouldn't be.
2. Port numbers over 3 characters don't work.
3. http://localhost is false but http://google is true. These are related as the return conditional for checking the local tld is negated (DomainValidator.java line 206). This causes valid local tlds to be rejected and things that don't make sense to be passed as true. (Thomas Noelcke).
