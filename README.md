# Partner Reference Application Extension 'Catering Management'

[![REUSE status](https://api.reuse.software/badge/github.com/SAP-samples/partner-reference-application-extension)](https://api.reuse.software/info/github.com/SAP-samples/partner-reference-application-extension)

> [!NOTE]
> As an SAP Partner, you can also follow our [discovery center mission](https://discovery-center.cloud.sap/protected/index.html#/missiondetail/4686/4971) to design, build, and operate a side-by-side, multi-tenant application using SAP Cloud Application Programming Model (CAP) on SAP BTP. The mission also includes tutorials on building tenant-specific extensions.

## Description

In the dynamic landscape of multi-tenant SaaS applications, extensibility is crucial for success. While standardized cloud software offers efficiency and regular updates, it often can't address every customer's unique needs, industry-specific requirements, or regulatory demands. When one customer requires a specialized feature, it's impractical to modify the core product for all users. Moreover, businesses need the flexibility to integrate with existing systems, innovate on top of standard solutions, and rapidly adapt to changing market conditions—all while maintaining a cost-effective approach that preserves the ability to receive regular software updates. This is where tenant-specific extensions become invaluable.

The Partner Reference Application Extension repository demonstrates how to achieve this flexibility by extending a deployed base application for an individual subscriber tenant. By leveraging the SAP Business Technology Platform (SAP BTP) and the SAP Cloud Application Programming Model (CAP), it acts as a "golden path" for partners. It enables partners to build extensions that address the unique needs of individual customers while preserving the core application's functionality for other tenants and adhering to SAP standards for scalability, security, and enterprise readiness.

It showcases the platform's flexibility and extensibility with features such as:

- Tenant-specific business model enhancements including extension fields, additional entities, annotations, and more
- Additional customer-specific web apps and APIs,
- Tenant-specific business logic and code extensions such as validations, determinations, and extension points
- Seamless integration with the base application
- Consistent user experience across extended and core functionality

<p align="center">
    <img src="./Tutorials/images/00_Partner-Persona.png" width="40%" title="You, as an SAP partner">  
</p>

### About the Sample Extension Catering Management

Imagine you're an event manager named Marco, and your job is to organize and host poetry slams. You run these events for **Gourmet Poetry Events**, a company known for organizing high-profile poetry slams that seamlessly blend spoken word artistry with gourmet catering experiences.

The base application [Poetry Slam Manager (PSM)](https://github.com/SAP-samples/partner-reference-application) helps you manage events and attendees, but selecting, tracking, and coordinating with caterers for your events adds complexity. To organize catering for events registered in the PSM app, use the extension provided by the partner to manage catering services.

While catering is an essential component of your events at **Gourmet Poetry Events**, other customers may not require this functionality. The extension is designed to accommodate both scenarios, enabling tenant-specific configurations without disrupting the core application's functionality for other tenants.

<p align="center">
    <img src="./Tutorials/images/00_pra_pre_architecture.png" width="70%" alt="Concept of tenant-specific extensibility" title="Concept of tenant-specific extensibility">  
</p>

The extension adds the following capabilities to the base application:

- Caterer Assignment: Assign caterers to specific poetry slam events and track their bookings.
- Caterer Data Management: View, add, and manage caterer information, including contact details, cuisine specialties, and availability.
- Caterer Capacity Validation: Validate that an assigned caterer's service capacity covers the event's maximum number of visitors, and block the event from being saved when the caterer can't serve all guests.
- Catering Task Integration: Add a dedicated catering task to the SAP S/4HANA Cloud Public Edition project created for an event.

**Join our community!**

Would you like to share your own ideas and best practices? Join our discussions about the Partner Reference Application in our [SAP Community](https://blogs.sap.com/2022/06/03/build-and-run-cloud-applications-on-the-sap-btp/).

## Requirements

The application is based on SAP BTP. Therefore, you need the following:

- An SAP BTP account, which includes SAP Business Application Studio as a standardized development environment
- GitHub as your code repository
- A fully deployed [Partner Reference Application](https://github.com/SAP-samples/partner-reference-application) in a provider account and a subscriber account

To get a more detailed list of the required entitlements, the proposed structure of subaccounts for the deployed Partner Reference Application, and the scaling effects of the multi-tenant solution, go to the [Bill of Materials](./Tutorials/01-BillOfMaterials.md).

The Partner Reference Application extension targets SAP partners. To learn more about becoming an SAP partner, see the [SAP partner program](https://www.sap.com/partners/partner-program.html). However, the tutorials also work for customers wanting to build tenant-specific extensions.

## Overview

This extension covers two main areas: 
- **Data model extensibility:** adding custom entities, fields, and a dedicated SAP Fiori UI
- **Business logic extensibility:** implementing custom validations and extension points

The tutorials and a complete working implementation of the sample extension are available in the `main` branch. If you prefer a quick start with a deployment of the catering extension including all features without further explanation, follow the [quick start guide](./Tutorials/05-Quickstart.md).

Updates to this repository are documented in the [change history](CHANGELOG.md).

## Tutorials

0. [Getting started and bill of materials: Learn about extensibility and get an overview of required entitlements](./Tutorials/01-BillOfMaterials.md)

1. Extend the application with **data model extensibility**:
   1. [Extend the data model with custom entities and fields](./Tutorials/02-DataModelExtensibility.md)
   2. [Develop an SAP Fiori UI for the extended entity](./Tutorials/03-FioriUIForExtendedEntity.md)
   3. [Go on a guided tour to explore the capabilities of the sample extension](./Tutorials/04-GuidedTour.md)

2. Enable **business logic extensibility**:
   1. [Code extensibility in SAP BTP CAP](./Tutorials/06-BusinessLogicExtensibility.md)
      1. [Validate data between extensible requirements and the base application](./Tutorials/06a-BusinessLogicExtensibility_ValidationUseCase.md)
      2. [Implement custom logic at base application extension points](./Tutorials/06b-BusinessLogicExtensibility_CustomExitUseCase.md)

3. [Troubleshooting guide for the extension application](./Tutorials/07-TroubleshootingGuide.md)

## More Information

- [Capire extensibility documentation](https://cap.cloud.sap/docs/guides/extensibility/): Learn how to extend SAP Cloud Application Programming Model applications.

Get to know the Partner Reference Application family:

- [Partner Reference Application](https://github.com/SAP-samples/partner-reference-application): The base "Poetry Slam Manager" multi-tenant SaaS application that this repository extends.
- [Partner Reference Application for a cross-stack extension](https://github.com/SAP-samples/cross-stack-partner-reference-extension): Explore the Partner Reference Application cross-stack extension **Poetry Slam Event Commerce** and combine SAP S/4HANA Cloud Public Edition on-stack extensions with SAP BTP-based multi-tenant solutions.
- [Partner Reference Application using ABAP RESTful Application Programming Model (RAP)](https://github.com/SAP-samples/abap-partner-reference-application): Explore the ABAP Partner Reference Application **Music Festival Manager** and learn how to develop multi-tenant solutions on the SAP BTP ABAP Environment.

## Known Issues

There aren't any known issues.

## Get Support

This repository is provided "as-is"; we don't offer support. For questions and comments, [join the SAP Community](https://answers.sap.com/questions/ask.html).

## License

Copyright (c) 2026 SAP SE or an SAP affiliate company. All rights reserved. This project is licensed under the Apache Software License, version 2.0 except as noted otherwise in the [LICENSE](LICENSE) file.

## Disclaimer

This repository contains sample code provided "as-is" for instructional purposes only. SAP makes no warranties and accepts no liability, except in cases of gross negligence or willful misconduct. All included data is fictitious and contains no real personal, confidential, or sensitive information. Do not use this tutorial app productively with real personal data. SAP is not responsible if anyone uses it to capture personal data.
