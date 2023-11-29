This is the recommended folder structure for HOT projects. It follows the taxonomy of technical documents.

:file_folder: **docs**
  - :file_folder: **user**. End-user documentation.
  - :file_folder: **dev**. Documentation on development process and environment setup. Anything to help developers develop!
  - :file_folder: **admin**. Documentation on system administration.
  - :file_folder: **system**. Documentation on the system itself.
    - :file_folder: **functional**. Functional category of documentation (see full taxonomy for details). Describes functional aspects of the solution.
    - :file_folder: **technical**. Technical category of documentation (see full taxonomy for details). Describes technical aspects of the solution.
      - :file_folder: **architecture**. Solution architecture. A "README.MD" file should tie all diagrams together and make them easy for user to navigate.
      - :file_folder: **design**. Detailed technical design. Sub folders should be named after each component or integration. 
      - :file_folder: **code** Code level technical documentation. Mostly auto-generated. (see full taxonomy for details).
