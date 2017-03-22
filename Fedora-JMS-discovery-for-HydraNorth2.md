# Fedora JMS discovery for HydraNorth2

The differences between HydraNorth?
* Later version of Fedora
  * JMS messages are changed. They are more cryptic (as no more fedora properties attribute, just types) but it gives more information, which is pretty much useless (there is a body now but not really any special information here that the headers do not give)
* Different model (uses PCDM)

## GenericWork Creation

### Click on "Share your work" (http://localhost:3000/concern/generic_works/new)

1. Creates `Hydra::AccessControl` object (3aad3c2c)
2. Updates `/dev` fedora container

### Add information, upload file, etc, and click "Save"

1. Creates a different `Hydra::AccessControl` object (afef8045)
2. Updates `/dev` fedora container
3. Creates `GenericWork` object
4. Updates `Hydra::AccessControl` object (afef8045)
5. Updates `/dev` fedora container
6. Updates `GenericWork` object
7. Creates `Hydra::AccessControls::Permission` object (for afef8045)
8. Updates `Hydra::AccessControl` object (afef8045)
9. Updates `GenericWork` object
10. Updates `Hydra::AccessControl` object (afef8045)
11. Creates a new `Hydra::AccessControl` object (10ede8e9)
12. Updates `/dev` fedora container
13. Updates `GenericWork` object
14. Creation of `ActiveFedora::IndirectContainer` object for `GenericWork` members?
15. Creates `FileSet` object for `GenericWork`
16. Updates `Hydra::AccessControl` object (10ede8e9)
17. Updates `/dev` fedora container
18. Updates `FileSet` object
19. Creates `Hydra::AccessControls::Permission` object (for 10ede8e9)
20. Updates `Hydra::AccessControl` object (10ede8e9)
21. Creates `ActiveFedora::Aggregation::Proxy` object for `GenericWork` members object (link for Fileset?) ?
22. Updates `ActiveFedora::IndirectContainer` object for `GenericWork` members
23. Updates `FileSet` object
24. Updates `GenericWork` object
25. Updates `FileSet` object
26. Updates `GenericWork` object
27. Creates `ActiveFedora::Aggregation::ListSource` object for `GenericWork` object (with hash?)
28. Updates `FileSet` object
29. Creates `ActiveFedora::Aggregation::ListSource` object for `GenericWork` object (no hash of 27?)
30. Updates `GenericWork` object
31. Updates `ActiveFedora::Aggregation::ListSource` object from #27
32. Updates `FileSet` object
33. Updates `FileSet` object
34. Updates `Hydra::AccessControls::Permission` object (for 10ede8e9)
35. Updates `FileSet` object
36. Updates `Hydra::AccessControl` object (10ede8e9)
37. Updates `FileSet` object
38. Creates `ActiveFedora::DirectContainer` object for `Fileset` (/files)
39. Creates `Binary/Bitstream` object for `Fileset`
40. Updates `FileSet` object
41. Updates `ActiveFedora::DirectContainer` object
42. Updates `Binary/Bitstream` object
43. Updates `Binary/Bitstream` object
44. Updates `Binary/Bitstream` object
45. Updates `Binary/Bitstream` object
46. Updates `Binary/Bitstream` object

### ActiveJobs kick off?

??? FITS and stuff ???

## Updating GenericWork

### Updates to title:

1. Updates `GenericWork` object
2. Updates `FileSet` object
3. Updates `ActiveFedora::Aggregation::ListSource` object
4. Updates `FileSet` object
5. Updates `ActiveFedora::Aggregation::ListSource` object (with hash)



### Permission change:

1. Updates `GenericWork` object
2. Updates `FileSet` object
3. Updates `ActiveFedora::Aggregation::ListSource` object
4. Updates `FileSet` object
5. Updates `ActiveFedora::Aggregation::ListSource` object (with hash).
6. Updates `Hydra::AccessControl` object
7. Updates `GenericWork` object
8. Creates `Hydra::AccessControls::Permission` object (2f0a0871 -- AccessControl for GenericWork)

Prompts if you want to continue with through with the  permission change???

9. Creates `Hydra::AccessControls::Permission` object (2e70d067 for FileSet)
10. Updates `FileSet` object
11. Updates `Hydra::AccessControl` object
12. Updates `Hydra::AccessControls::Permission` object (2e70d067) (read object for public group)
13. Updates `Hydra::AccessControls::Permission` object (cd72a4e1) (write object for depositor)

why all the Accesscontrol objects? filesets and genericworks have their own ACLs i guess