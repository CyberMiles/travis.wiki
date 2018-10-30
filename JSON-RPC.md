## JSON-RPC methods

Travis is compatible with Ethereum so most methods especially the ones for normal transaction are the same with Ethereum. Please refer to [Ethereum JSON-RPC](https://github.com/ethereum/wiki/wiki/JSON-RPC) for more information.

Here are the additional methods:

* cmt
  * cmt_syncing
  * cmt_getBlockByNumber
  * cmt_getTransactionByHash
  * cmt_getTransactionFromBlock

* cmt stake validator
  * cmt_declareCandidacy
  * cmt_updateCandidacy
  * cmt_withdrawCandidacy
  * cmt_verifyCandidacy
  * cmt_activateCandidacy
  * cmt_deactivateCandidacy
  * cmt_setCompRate
  * cmt_updateCandidacyAccount
  * cmt_acceptCandidacyAccountUpdate
  * cmt_queryValidator
  * cmt_queryValidators
  * cmt_queryAwardInfos

* cmt stake delegator
  * cmt_delegate
  * cmt_withdraw
  * cmt_queryDelegator

* cmt governance
  * cmt_proposeTransferFund
  * cmt_proposeChangeParam
  * cmt_proposeDeployLibEni
  * cmt_proposeRetireProgram
  * cmt_vote
  * cmt_queryProposals
  * cmt_queryParams


