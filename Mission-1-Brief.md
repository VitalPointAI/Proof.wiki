# The Proof Data Centric Security Platform Mission 1

## Mission Objective:

Create a data-centric security (DCS) platform that enables entities (people and things) to upload data objects described by relevant attributes and programmable policies that enable that data to regulate data access and provide data provenance and authenticity guarantees when subsequently retrieved and used.
  
### Supporting Objectives

1. Create a mechanism for dynamically creating NEAR implicit accounts for members of an active directory
   * Must associate/link the implicit account to the member active directory identity
   * Must be able to store, retrieve, and update securely
   * Must maintain awareness of all implicit accounts that have been associated with an identity
   * Should mint an identity NFT and issue it to the created account, including all information required by SAML
   * Should provide ability to make the association public/private
2. Create a log-in flow for users to enter the application using a Microsoft account (linked to their AD entry) 
3. Create a mechanism for data upload (C)
   * Provides user a choice of supported storage options
   * Able to dynamically create a storage resource if doesn't currently exist
   * Mints a data attribute NFT on upload that includes relevant metadata such as data steward (linking data to entity that provides it)
   * Minimum attributes should be the 10 attributes required for potential SABRE integration
   * Includes an attribute that enables data verification (e.g. hash)
4. Create ability to interact with (RUD) that data via managed API
   * GraphQL endpoint
   * Endpoint authentication managed by a data access NFT that specifies parameters of data use (e.g., time)
   * RUD access/rights controlled by relevant endpoints/policies/NFT based attribute access controls
   * Provides a visible guarantee that data retrieved is identical to latest version of the data as submitted by its data steward


Requirement details should follow