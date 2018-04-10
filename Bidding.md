When [Architecture](Architecture) is completed, each component is sent out for bidding to the DappDevs
[Bidding Network](BiddingNetwork), a decentralized marketplace where DappDevs members bid on projects.

Each component has a static reputation and payout bid, which the [Project Manager](ProjectManager) designed
using data from analysis of prior projects via the [Pricing Analysis Tool](Pricing). The Project Manager
must stake 50% of the static reputation cost to each component to put it out for bid.

Bids are committed using a 2-step process, wherein Step 1 the pre-commit is sent in by all participants,
along with an amount of DappDevs reputation equal to or greater than the static reputation, and wherein
Step 2 that bid is revealed, all participants are allowed to withdraw their staked reputation, and the winner
burns their reputation in order to accept the project. If the winner does not accept the project within 3 days,
the 2nd highest bid will have an opportunity to steal the bid for 2 days after, and then the 3rd and lower will
be able to for 1 day after that.

If no bid is cast or accepted during the bidding period, the Project Manager's staked reputation is added to the total,
and the first participant to accept the bid by staking the static reputation amount wins the bid.

When the bid is accepted, the deadline logic is started.