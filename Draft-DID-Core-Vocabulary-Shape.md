```
@prefix : <https://www.w3.org/ns/did/core-vocabulary#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@base <https://www.w3.org/ns/did/core-vocabulary> .


:DIDDocument a sh:NodeShape ;
    sh:property 
        [
            sh:path :subject ;
            sh:pattern "^did:[a-z0-9]+:[a-zA-Z0-9.-_]+" ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
            rdfs:comment "There MUST be one and only one subject" ;
        ],[
            # Not clear from the spec whether the the value should be, possibly, an rdf:List (the spec refers to an ordered set...)
            sh:path :controller ;
            sh:pattern "^did:[a-z0-9]+:[a-zA-Z0-9.-_]+" ;
        ],[
            sh:path :alsoKnownAs ;
            sh:nodeKind sh:IRI ;
        ],[
            sh:path :assertionMethod ;
            sh:class :VerificationMethod ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ],[
            sh:path :authentication ;
            sh:class :VerificationMethod ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ],[
            sh:path :capabilityDelegation ;
            sh:class :VerificationMethod ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ],[
            sh:path :capabilityInvocation ;
            sh:class :VerificationMethod ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ],[
            sh:path :keyAgreement ;
            sh:class :VerificationMethod ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ],[
            sh:path :service ;
            sh:class :Service ;
            sh:nodeKind sh:BlankNodeOrIRI ;
        ];
.


:VerificationMethod a sh:NodeShape ;
    sh:property [
        sh:path :controller ;
        sh:pattern "^did:[a-z0-9]+:[a-zA-Z0-9.-_]+" ;
    ],[
        sh:path rdf:type ;
        sh:nodeKind sh:IRI ;
        sh:minCount 1 ;
    ] ;
.


:JWKorBase58 a sh:NodeShape ;
    rdfs:comment "This node does not appear in the ontology; it is only introduced to make the SHACL Shape graph more readable." ;
    sh:xone (
        [
            sh:path :publicKeyBase58 ;
            sh:nodeKind sh:Literal ;
            sh:minCount 1 ;
            sh:maxCount 1 ;
        ]
        [
            sh:path :publicKeyJwk ;
            sh:nodeKind sh:BlankNodeOrIRI ; 
            sh:minCount 1 ;
            sh:maxCount 1 ;
        ]
    ) ;
.


:RsaVerificationKey2018 a sh:NodeShape ;
    sh:and (
        :VerificationMethod
        [
            sh:path :publicKeyPem ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
        ]        
    )
.


:Ed25519VerificationKey2018 a sh:NodeShape ;
    sh:and (
        :VerificationMethod
        :JWKorBase58
    )
.


:SchnorrSecp256k1VerificationKey2019 a sh:NodeShape ;
    sh:and (
        :VerificationMethod
        :JWKorBase58
    )
.


:Secp256k1Koblitz a sh:NodeShape ;
    sh:and (
        :VerificationMethod
        :JWKorBase58
    )
.


:X25519KeyAgreementKey2019 a sh:NodeShape ;
    sh:and (
        :VerificationMethod
        :JWKorBase58
    )
.


:Service a sh:NodeShape ;
    sh:property [
        sh:path :verificationMethod ;
        sh:class :VerificationMethod ;
        sh:nodeKind sh:BlankNodeOrIRI ;
    ],[
        sh:path :serviceEndpoint ;
        sh:nodeKind sh:BlankNodeOrIRI ;
        sh:maxCount 1 ;
        sh:minCount 1 ;
    ],[
        sh:path rdf:type ;
        sh:nodeKind sh:IRI ;
        sh:minCount 1 ;
    ] ;
.

```