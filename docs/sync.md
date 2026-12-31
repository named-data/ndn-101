# Synchronization

Suppose you go offline while a teammate is editing a shared notebook. When you reconnect, you know the name of the notebook and the last edit you saw. How do you find out which edits you missed?

**Sync** lets participants exchange a summary of the publications they know about. Each participant can then request the publications it wants by name. Applications can use this pattern for chat messages, shared documents, or routing updates.

## Read a state vector

In [State Vector Sync version 3](https://github.com/named-data/StateVectorSync/blob/main/Specification.md) (SVS), a producer numbers its publications starting at 1. The producer also records a **bootstrap time** in Unix seconds. This identifies the sequence of publications that began at that time.

Imagine a group named `/notebook`. Your copy and a peer's copy report the following highest sequence numbers.

| Producer | Bootstrap time | Your copy | Peer | Newly announced to you |
| --- | --- | --- | --- | --- |
| `/alice` | 1700000000 | 7 | 9 | 8 and 9 |
| `/alice` | 1700000200 | — | 1 | 1 |
| `/bob` | 1700000001 | 4 | 2 | None |

Alice lost her local state and started again with a new bootstrap time. Publication 1 in the new sequence is a different object from publication 1 in her previous sequence. A producer that can restore its saved state should keep its bootstrap time.

To merge the summaries, keep the larger sequence number for each producer and bootstrap time. A missing pair counts as zero. You now know about three more publications. Your knowledge of Bob's publications stays at 4.

## From an announcement to a publication

1. Participants register the group prefix with its protocol version, here `/notebook/v=3`. Forwarders need a way to deliver Sync Interests to multiple participants, such as a multicast forwarding strategy.
2. A participant sends a Sync Interest containing a signed Data packet with its state vector in the Interest's application parameters. The Interest name includes a digest of those parameters. Participants exchange summaries periodically and when they publish. A Sync Interest expects no Data reply.
3. After validating the announcement under the group's [trust policy](security/trust-model.md), compare the received state with your own. With the default naming convention, one of the publications you can now request is `/alice/notebook/t=1700000000/seq=8`.
4. Send a separate [Interest](connectivity/communication-model.md) for that publication. Validate the returned Data before using it. The application decides how to apply the edit.

!!! tip "Track retrieval separately"
    If publication 8 is unavailable, you still know Alice has announced publication 9. Keep track of outstanding retrievals so you can retry. A [repository](storage.md) can keep publications available while their producer is offline.

## Explore further

- Compare the [SVS examples in C++](https://github.com/named-data/ndn-svs/tree/master/examples) with the [protocol's example of a producer restarting](https://github.com/named-data/StateVectorSync/blob/main/Specification.md#53-state-sync---re-bootstrap).
- Read about [SVS publish/subscribe](https://github.com/named-data/StateVectorSync/blob/main/PubSubSpec.md) to see how applications can map sequence numbers to application-defined names.
- Explore [PSync](https://github.com/named-data/PSync) for a different design that supports subscriptions to selected prefixes.
