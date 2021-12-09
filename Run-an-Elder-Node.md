## Your Fango daemon is programmed to easily function as a network **Service-Node**. 
 This can be done when launching ``fangod`` just by enabling the daemon flag of

**``--fee-address=``**
 along with a Fango address where you wish to have your future earnings sent.


***

_such as..._ 


<sup>``
./fangod --restricted-rpc --rpc-bind-ip=0.0.0.0 --rpc-bind-port=18180 --fee-address=fango28CZKzRmpNcmfGfw4esY7UJxu5KmJ5wJGrykRSAVETCfA3yHe28c5Me8f6bSBF19s6p4Vi2yA1ry4Td8KnhKtDZYPVbUp9
``</sup>

***

This will allow your node to help process transactions for other users* whom need only make single transactions without the bother of downloading and hosting the full blockchain history.  Elder Nodes therefore provide a service to any network wallets which prefer speed & ease-of-use, over need to store the entire Fango blockchain on their machine.


> Elder Node operators earn 0.25% of each transaction for every transaction their node processes.
(percentage of 0.25% is based on Total Amount with each transaction) The maximum fee amount that any service node can earn per transaction is capped at 10 XFG.

***

<sup>(*Nodes are chosen either directly by sender using remote-node list within fango-wallet; or will otherwise chosen @ random if no specific node is selected at time of transaction by sender)</sup>

Make sure to add your Elder Node to the list of remote nodes [here](https://github.com/FandomGold/service-node-list) so your node is listed as an option for remote-mode users in Fango GUI wallets.