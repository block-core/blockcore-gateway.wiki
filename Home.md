# Blockcore Platform

Note: "Blockcore Platform" is a work-in-progress name and likely not the final name for this stack of technologies.

> The Blockcore Platform is a distributed system that integrates with Blockcore Blockchain technologies.

The Blockcore Platform can be used to build distributed apps and systems, that store data and metadata off-chain, but utilize the blockchain for data integrity, data validation and signing.

The Blockcore Platform takes inspiration from the Decentralized Identifiers (DIDs) specification, but is not a full implementation and is not compatible with DID. Support for DID is likely in the future as DID matures the SDK and tooling.

## Blockcore Platform Hubs

The Blockcore Platform hubs 

> "are decentralized off-chain personal data stores that give complete control and autonomy to their owner. They allow users to store their sensitive data - profile data, official documents, contact information, and more - in a way that prevents anyone from using their data without the user's explicit permission. Users can securely share their data with other people, apps, and businesses, giving access to the minimum data necessary and retaining a record of who has access to what. App developers can reduce the complexity of data management & compliance by storing sensitive data in the user's hub and reducing their own risk of data breach. Identity hubs enable a new wave of apps and services that respect a user's privacy and ownership of their personal information." - Microsoft DID Project

## How does it work?

The [Microsoft DID Project](https://didproject.azurewebsites.net/) explains how the overall architecture of the Blockcore Platform functions, but it is implementation with differences in the API.

Users can generate identities, they register their identity with the hubs, and their identity includes which hubs store their data collections. All public hubs will distribute identities across to all hubs, so any app that needs to query for an identity should be able to discover the identity profile no matter which hub receive the request.

Data is distributed to the hubs specified in the user profile.

A user can host their own private hub and keep full control of their data, or they can store on free public hosted services, paid services or even run private networks with separate hubs and nodes.

Hubs can invoice storage costs to the identities. Profile for an identity can contain invoice address. A hub that is paid, might reject incoming data storage requests unless the profile contains a known invoice address.

## Identities

User can create any number of identities and can be be completely anonymous, no additional meta data is needed to use the platform. Extra metadata can be used to build an online profile that is more easily known by others.

In case of lost or stolen keys, the platform will support key redirect for storage. This must be implemented early in the development to ensure user have a good way of recovering their data if needed.

Key for identity can be generated and stored individually, but we suggest relying on HD based keys and utilize the 302 (working purpose code) purpose for identities.