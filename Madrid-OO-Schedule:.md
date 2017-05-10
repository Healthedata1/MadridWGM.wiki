

**Saturday – Thursday:**
- Q1 = 10:00 AM – 11:30 PM
- Q2 = 12:00 PM – 1:30 PM
- Q3 = 2:45 PM – 4:00 PM
- Q4 = 4:30 PM – 6:00 PM
 
**Friday**
- Q1 = 9:00 AM – 10:30 AM

---
#### Tentative OO FHIR Agenda for Madrid*

- *TUE Q4*: FHIR Trackers/Block Vote (see GForge)

- *WED Q1*: AP reporting using DR, [DR examples (GF#12240)](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12240)?
  - 22638-1 	Pathology report comments [Interpretation] Narrative
  - Todo  more diagrams of
  - DR reports with inline elements and using Extensions
  - Todo create the diagrams for micro examples comparing existing with proposed.

- *WED Q2*: Specimen definition (Claude, Francois, Lorraine?)  review 

- *WED Q3 (OO/PC/FHIR JT)*:(Defer to PC for other topics) [GF#12966](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12966) ,[GF#12673](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12673), ProcedureRequest/ReferralRequest Boundaries- [13196](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=13196)



- *WED Q4*:  [GF#10170](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=10170) Device/Device Definition  (Jose to facilitate)

Device definition questions

profiles for type ( descriptive attributes and instance (identifying attributes)

- Device Instance could point to a kind.

- Need context/Use cases for moving things around in resource.

- Add to notes instance vs definitional elements.

- bantied idea of a udi string as an choice when referencing Devices.


- *Thur Q1 (OO/CDS/PC JT)*:  SpecimenDefinition, Ordering Services, Device/Device Definition 

- *Thur Q2 (OO/FHIR JT )*:  FHIR Planning, Observation and Patient Reported Data (Me), Vision Rx (Lorraine),  LVID (Mel from Epic), [GF#12913](http://gforge.hl7.org/gf/project/fhir/tracker/?action=TrackerItemEdit&tracker_item_id=12913) Add Media as an OO resource


#### Tentative PC FHIR Agenda for Madrid*

- Tue Q2  FHIR-I  + PC

#### Tentative PHARM FHIR Agenda for Madrid*

#### Tentative FHIR-I FHIR Agenda for Madrid*

modeling as openEHR models
create logical models
create IG lab obs.

Harmonization

July Thing in HSPC sponsored event.

Topics:

- IHE interested in IG publishing
- Git repo for HL7 internal master Vocabulary all families.
    - canonical xml serialize form
    - affects fhir authoring process
    - questions around policy
- US dev days
    - location tbd

- IGs
   - Make easier to use
   - Align with Furore tools
   - Swaggerize:  Shogan(aus) generate from CS?
      - issues with authorization for making possible for every server to implement a swagger file
      - good for documentation generation
      - good for enduser discovery 
      - possible for generation in other languages

- Artifact Registries
   - Dieterle's project not a dependency on our registry
   - registry.fhir.org
   - Furore is lead vendor
        - scope
            - conformance resources
            - examples? -no more
            - multiple versions?
        - free for first year of funding
        - international
   - Push only
   - Functions
      - validate stuff
      - subscription
   - Time Frame: months
   
- Tools
  - publishing igs
   - when to upload to reg.fhir.org
  - cgit - ideal ig should be in terms of logical content
   - practical subset
      1. Use Case
      1. Set of SD
      1. etc
   - see example

- Processes

- Redo FM resources
  - Charge item
  - Item in Claim

#### Tentative PHER  FHIR Agenda for Madrid*

#### PA FHIR Agenda for Madrid*

- Tue Q1  (joint with FHIR-I)
 
Tue Q1 -PA
CHIP questions:
-  New Resource - appropriate for ACO
-  What to use for Insurance plans?

Still need formal guides for FMM 4/5

priorities

1. directory resource
1. scheduling resource
    - Cooper working on both Argonaut and SOA so hope to feed off another.


    Michael -epic,  Andrew - cerner

    draft an infant newborn example for PA

    speak with Jim Case  and Mike re the mapping of PID 35 to FHIR.

    .animal.species --> PID-35 Taxonomic Classification Code (CWE) 01539   (e.g. species and/or breed)  

example:  'Canine', 'Labrador Retriever'

    .animal.species --> PID-37 Strain (ST) 01541  ???
example:  'dekalb xyz'  ( broiler chicken strain)

    in v2 no species breed?  k9 ,  golden?

- Tues Q3

SOA scheduling on FHIR a.k.a  services services services

Updates

HP made a specification for gov




*Tentative Argonaut Agenda for Madrid*
Lunch Wed Scheduling Lunch notes:

1. Brian P: reviewed other work:
(Andrew, Cooper involved in both)
   - HL7/SOA/OMG hssp
      - templates for producing a scheduling service.
   - DOD/VA efforts:  still in early stages (Jenni is on calls)

1. Clarify use cases
   - Need Case 0 as a separate use Case
   - Separate case 1 into scheduling a service/procedure (e.g., School PE or an xray) a layer below scheduling a specialty ( e.g., Dermatologist).   vs a searching for a provider (e.g., Dr Smith)

1. Next steps

   - Create detailed interaction Diagrams.


*Tentative Brian P Agenda for Madrid*

Lunch Wed or T Q3
T, W, T, Q5
F Q1 

*Tentative Lloyd publishing Agenda for Madrid*

Lunch Thurs




