---
title: "Supporting Quantum-Safe Algorithms in DNSSEC with Local Resolver Policy"
abbrev: "Quantum-Safe Local Resolver Policy"
category: info

docname: draft-jabley-dnsop-local-signing-algorithm-policy-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dnssec
 - local policy
 - algorithm
 - PQC
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "ableyjoe/draft-jabley-dnsop-local-signing-algorithm-policy"
  latest: "https://ableyjoe.github.io/draft-jabley-dnsop-local-signing-algorithm-policy/draft-jabley-dnsop-local-signing-algorithm-policy.html"

author:
 -
    fullname: "Joe Abley"
    organization: Cloudflare
    email: "jabley@cloudflare.com"

normative:

informative:
  FIPS204:
    title: "Module-Lattice-Based Digital Signature Standard"
    author:
      - org: "National Institute of Standards and Technology (NIST)"
    date: 2024-08
    seriesinfo:
      FIPS: PUB 204
    target: https://doi.org/10.6028/NIST.FIPS.204

--- abstract

Security-aware resolvers validate signatures, where available, in
order to protect their clients from inauthentic data.  DNSSEC treats
all algorithms as equal when it comes to validation, such that a
single valid signature is considered sufficient proof of authenticity,
and data are only to be judged to be inauthentic if all available
signatures are found to be invalid. However, a resolver might have
a different local policy, e.g. in its handling of quantum-safe
signatures.  This document discusses such local policy and defines
an Extended DNS Error that a resolver can use to indicate to a
client that a response failed validation because of it.

--- middle

# Introduction {#intro}

DNS Security Extensions (DNSSEC) are specified in {{!RFC9364}}.

DNSSEC provides a mechanism to attach cryptographic signatures to
a subject RRset.  Signatures are encoded in a DNS message alongside
the subject RRset as one or more RRSIG RRs with the same owner name
and class, whose Type Covered field matches the type of the subject
RRset ({{Section 3 of !RFC4034}}). Different RRSIG RRs covering the
same RRset might correspond to different signing keys and different
signing algorithms.

In {{Section 5.3.3 of !RFC4035}} the process for determining the
authenticity of an RRset with more than one associated signature (RRSIG)
is considered. The specification {{!RFC4035}} defers the matter of
whether every RRSIG needs to be checked individually to local policy:

>   If other RRSIG RRs also cover this RRset, the local resolver security
>   policy determines whether the resolver also has to test these RRSIG
>   RRs and how to resolve conflicts if these RRSIG RRs lead to differing
>   results.

This guidance is further clarified in {{Section 5.4 of !RFC6840}} as
follows:

<!-- The capitalised key words quoted from RFC 6840 in this section
     are spelled with a character reference (&#83;HOULD and so on) so
     that they are not tagged as BCP 14 key words. They are quotations,
     not requirements of this document. Please do not re-tag them. -->

>    This document specifies that a resolver &#83;HOULD accept any valid RRSIG
>    as sufficient, and only determine that an RRset is Bogus if all
>    RRSIGs fail validation.
>
>    If a resolver adopts a more restrictive policy, there's a danger that
>    properly signed data might unnecessarily fail validation due to cache
>    timing issues.  Furthermore, certain zone management techniques, like
>    the Double Signature Zone Signing Key Rollover method described in
>    Section 4.2.1.2 of {{?RFC6781}}, will not work reliably.  Such a
>    resolver is also vulnerable to malicious insertion of gibberish
>    signatures.

The Double-Signature Zone Signing Key Rollover method is in fact
described in {{Section 4.1.1.2 of ?RFC6781}}; the section number in
the quoted text appears to be an error.

{{Section 5.11 of !RFC6840}} makes a similar point about algorithms
signalled in a zone's DS RRset:

>   Validators
>   &#83;HOULD accept any single valid path.  They &#83;HOULD NOT insist that all
>   algorithms signaled in the DS RRset work, and they &#77;UST NOT insist
>   that all algorithms signaled in the DNSKEY RRset work.

This document describes one such "more restrictive policy" relating
to the introduction of quantum-safe algorithms in DNSSEC, and
defines a signal that can be used to inform a relying party that
validation failed because of such a policy.


# Conventions and Definitions

This document uses DNS terminology as described in {{!RFC9499}}.

This document specifies no requirements of its own. Capitalised key
words that appear in text quoted from other documents have the
meanings given to them in those documents.

This document applies the phrase "quantum-safe" to cryptographic
algorithms and signatures made by those algorithms in the loose
sense of offering acceptable protection against cryptanalytic attack
by a quantum computer. This usage is consistent with general,
contemporary discussion of so-called post-quantum cryptography.

This document uses the phrase "quantum-unsafe" to mean something
that is not quantum-safe.


# Deployment of Quantum-Safe Algorithms in DNSSEC {#deployment}

Certain cryptographic algorithms have been identified as being too
weak to withstand cryptanalytic attack by a quantum computer.
Examples of such algorithms used in DNSSEC are ECDSA Curve P-256
with SHA-256 {{?RFC6605}} and RSA/SHA-256 {{?RFC5702}}. In this
document we refer to such algorithms as quantum-unsafe.

However, there exist other algorithms that are considered quantum-safe,
such as Module-Lattice-Based Digital Signature Standard {{FIPS204}}
whose use in DNSSEC as ML-DSA-44 is described in
{{?I-D.westerbaan-dnssec-mldsa}}.

Quantum-safe algorithms are not widely deployed in DNSSEC at the
time of writing, and there is no known prediction of their rapid
deployment. DNSSEC validators disregard DS records that specify
algorithms they do not support, and treat a zone for which no
supported algorithm remains as unsigned ({{Section 5.2 of !RFC4035}},
{{Section 5.2 of !RFC6840}}).

To publish data in the DNS with broad integrity protection for
relying parties that includes the use of quantum-safe algorithms,
it is therefore necessary to include multiple signatures over the
subject data: signatures with widely deployed, quantum-unsafe
algorithms for the legacy population of validators and also signatures
with poorly deployed, quantum-safe algorithms intended for validators
that support them.  Signing with quantum-safe algorithms alone would
afford no integrity protection at all to the legacy validator
population.

The classification of algorithms as quantum-safe or quantum-unsafe
imagines a future in which the ability to validate a signature made
by a quantum-unsafe algorithm no longer provides sufficient confidence
that the signed data are authentic. However, a signature over the same
data by a quantum-safe algorithm would provide that confidence, to
a validator that is equipped to use it.

# A Local Policy for Quantum-Safe Validation {#local_policy}

A validator that supports one or more quantum-safe algorithms might
implement the following local policy.

For a zone whose authenticated DS RRset, or whose configured trust
anchor, includes a quantum-safe algorithm that the validator supports, a signature made using a quantum-unsafe algorithm
is not considered sufficient to authenticate any RRset in that zone.
Such an RRset is authenticated only by a valid signature made using a
supported quantum-safe algorithm that is present in the DS RRset; if
no such signature validates, the RRset is treated as Bogus, regardless
of the validity of any signature made using a quantum-unsafe algorithm.

For a zone whose authenticated DS RRset includes no supported
quantum-safe algorithm, validation proceeds as specified in
{{!RFC4035}} and {{!RFC6840}}.

This policy departs from the guidance in {{Sections 5.4 and 5.11 of RFC6840}}
quoted in {{intro}}.

## Why the Policy is Keyed on the DS RRset {#downgrade}

A simpler policy might ignore signatures made using quantum-unsafe
algorithms whenever signatures made using quantum-safe algorithms
are present in a response. Such a policy provides no protection
against the attack it is intended to address: an attacker able to
forge quantum-unsafe signatures could simply remove the quantum-safe
signatures from the response, leaving a forged quantum-unsafe signature
that the validator would accept. This downgrade attack is also
described in {{Section 7.2 of ?I-D.westerbaan-dnssec-mldsa}}.

Keying the policy on the algorithms signalled in the authenticated
DS RRset means that the absence of a quantum-safe signature is
detected, rather than silently tolerated.

## Dependency on the Chain of Trust {#chain}

The DS RRset that signals the use of a quantum-safe algorithm in a
zone is itself signed by the parent zone. If the parent zone is
signed only with quantum-unsafe algorithms, an attacker able to forge
those signatures can also forge a DS RRset for the child zone that
omits the quantum-safe algorithm, and the downgrade attack described
in {{downgrade}} becomes possible again one level up.

The policy described in {{local_policy}} therefore provides protection
against a quantum-capable attacker only for zones where every DS
RRset in the chain of trust, from the trust anchor down, is itself
protected by a quantum-safe signature that the policy requires. For
other zones it adds the failure modes described in
{{Section 5.4 of RFC6840}} without a corresponding gain in security.

## Responses Without Quantum-Safe Signatures {#omitted}

Signatures made using quantum-safe algorithms can be large. An
authoritative server might omit some signatures from responses sent
over UDP in order to limit response size, or a response might be
truncated. A validator implementing the policy described in
{{local_policy}} that receives a response over UDP that lacks an
expected quantum-safe signature can retry the query over a stream
transport, such as TCP {{?RFC7766}}, DNS over TLS (DoT) {{?RFC7858}},
DNS over HTTPS (DoH) {{?RFC8484}} or DNS over QUIC (DoQ) {{?RFC9250}},
before concluding that the RRset is Bogus.


# Signals to Clients of Resolvers {#signal}

The local policy described in {{local_policy}} would have the effect
of turning some DNS responses that might otherwise have been returned
to a client into SERVFAIL responses: in particular, when validation of
a quantum-unsafe signature over some RRset succeeded while validation
of a quantum-safe signature over the same RRset did not. This applies
to negative responses {{?RFC2308}} whose NSEC or NSEC3 RRsets fail
validation under the policy, as well as to positive responses.

A resolver that returns a SERVFAIL response for this reason can
include the Extended DNS Error (EDE) {{!RFC8914}} "DNSSEC Bogus
(Local Policy)", defined in {{ede}}, to distinguish the failure from
one that would have occurred without the policy.

## Extended DNS Error: DNSSEC Bogus (Local Policy) {#ede}

A resolver can return this Extended DNS Error when a response fails
validation under a local policy that is more restrictive than the
guidance in {{Sections 5.4 and 5.11 of RFC6840}}, and would not have
failed validation without that policy. The policy described in
{{local_policy}} is one example of such a policy; this Extended DNS
Error is not specific to it.

A human-readable explanation of the specific policy in force can be
included in the EXTRA-TEXT field, as described in
{{Section 2 of RFC8914}}.

The structured EXTRA-TEXT format described in
{{?I-D.ietf-dnsop-structured-dns-error}}, and the references to
filtering databases built on it in
{{?I-D.ietf-dnsop-filtering-transparency}}, are not used here.
Those mechanisms apply to responses that have been filtered and are
specified for use with the "Blocked", "Filtered", "Censored" and
"Blocked by Upstream DNS Server" errors; a validation failure is not
a filtering decision.


# Security Considerations

This document provides an example of local policy relating to DNSSEC
validation that could be employed by the operator of a security-aware
resolver to address weaknesses in quantum-unsafe signing algorithms.

The protection the policy offers depends on how it is keyed and on
the chain of trust above the zone concerned, as described in
{{downgrade}} and {{chain}}. A policy that is triggered only by the
presence of quantum-safe signatures in a response offers no protection
against a quantum-capable attacker.

{{Section 5.4 of RFC6840}} lists the costs of a validation policy
that is more restrictive than accepting any valid signature. They
apply here:

* A validator applying this policy is vulnerable to the insertion of
  invalid quantum-safe signatures by an attacker able to modify
  responses, which can cause authentic data to be treated as Bogus.
  An attacker in that position can generally deny service in other
  ways, but the policy adds one more.

* Cache timing issues can cause properly signed data to fail
  validation, for example when a quantum-safe algorithm is added to
  or removed from a zone and cached DS, DNSKEY and RRSIG RRsets of
  different ages are combined during validation. Zone operators
  introducing quantum-safe algorithms need to follow the timing
  considerations for algorithm rollovers in {{?RFC6781}} and
  {{?RFC7583}}.

Local policy is often no friend of interoperability. In this case
the parties affected by local policy decisions might well have made
an informed decision to use a resolver with known local policy, in
which case resulting differences in validation behaviour will
presumably be well-aligned with the relying parties. However,
particular resolvers are also commonly assigned to devices without
an informed decision-making process with an end user, in which case
differences in behaviour might be surprising.

The Extended DNS Error described in {{signal}} provides a
mechanism for a resolver operator to communicate the existence of
local policy to a client such that the reason for the different
behaviour can be better understood. Like other Extended DNS Errors,
it is not authenticated and can be forged by an attacker able to
modify responses ({{Section 6 of RFC8914}}).

# IANA Considerations {#iana}

IANA is requested to register the following entry in the "Extended
DNS Error Codes" registry {{!RFC8914}}, in the First Come First
Served range:

INFO-CODE:
: TBD1

Purpose:
: DNSSEC Bogus (Local Policy)

Reference:
: {{ede}} of this document

--- back

# Acknowledgments
{:numbered="false"}

Your name here, etc.
