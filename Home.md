Welcome to the Argo-PD wiki!

**Provider Directory**
----------------------

The Argonaut project Provider Directory guide provides the foundation for a robust provider directory. It outlines the key data elements for any provider directory and basic query guidance for 4 use cases.

The requirements for the Argonaut Provider Directory data model were drawn from [IHE Healthcare Provider Directory] and the [ONC Provider Directory Workshop].

#### Use Cases

1.  Practitioner search by demographics
    -   Name
    -   Specialty

2.  Practitioner search within a region (city, state)
    -   Practitioner or specialty within a specified distance - 10 miles from patient home
    -   Show me every one of this specialty in the city

3.  Organization and facility search by attributes
    -   Name
    -   Address

4.  Practitioner search by organizational relationships
    -   Practitioner in a specific health organization (e.g. Baptist Health Organization)
    -   Practitioner in a specific clinic (e.g. West Clinic)

#### Example Searches

1.  Locate a Provider's Direct address
    1.  Search Practitioner by [Name] or [Specialty]
    2.  Select appropriate Practitioner
    3.  Retrieve Direct address from Practitioner.role.endpoint

2.  Locate a Provider's phone or fax number at a location
    1.  Search Practitioner by [Name] or [Speciality][Specialty]
    2.  Select appropriate Practitioner.
    3.  Retrieve Practitioner.role.telecom with Patient.telecom.system=phone|fax

#### Assumptions and Preconditions

Electronic service information will be available when the Practitioner or Organization is returned

Additional implementation guidance on the use cases and core data elements will be required. For example:

-   Pushing updates to central directory
-   Bulk registry download

### Requirements

-   [Practitioner]
-   [PractitionerRole]
-   [Organization]
-   [Location]
-   [Endpoint]

### [Argonaut Provider Directory Connectathon]

------------------------------------------------------------------------

  [IHE Healthcare Provider Directory]: http://ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_Suppl_HPD.pdf
  [ONC Provider Directory Workshop]: https://confluence.oncprojectracking.org/display/PDW/Workshop+Documents
  [Name]: http://argonautwiki.hl7.org/index.php?title=Practitioner#GET_.5Bbase.5D.2FPractitioner.3Ffamily.3D.5Bstring.5D.26given.3D.5Bstring.5D
  [Specialty]: http://argonautwiki.hl7.org/index.php?title=Practitioner#GET_.5Bbase.5D.2FPractitioner.3Fspecialty.3D.5Bsystem.5D.7C.5Bcode.5D
  [Practitioner]: Practitioner "wikilink"
  [PractitionerRole]: PractitionerRole "wikilink"
  [Organization]: Organization "wikilink"
  [Location]: Location "wikilink"
  [Endpoint]: Endpoint "wikilink"
  [Argonaut Provider Directory Connectathon]: 2016_11_Argonaut_Provider_Directory_Connectathon_2 "wikilink"