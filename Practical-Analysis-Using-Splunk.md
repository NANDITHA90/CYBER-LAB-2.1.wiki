# Practical Analysis - SPLUNK

## 1) What is SPLUNK ?

- **Splunk** is a unified data platform that allows teams to work together or individually to ensure machine critical digital system stay secure and reliable.

- **Splunk** is a software platform designed for **searching**, **monitoring**, and **analyzing** machine-generated data.

- Whether in **IT-Ops**, **DevOps**, **SecOps**, **Splunk** can provide the key to enterprise resilience and help to build a safer digital world.

- Primary features of Splunk makes machine data **available**, **accessible**, **usable** to everyone in organization.

- Heart of Splunk is **index**, which contains the machine data from sources such as servers, network devices and web applications.

- Splunk is a software platform designed for searching, monitoring, and analyzing machine-generated data. It is widely used for log analysis, security information and event management.

- It **enables** organizations to gain insights into their data through a user-friendly interface, making it easier to **visualize**, **correlate**, and **extract** valuable information from large datasets.

- It provides a scalable and versatile solution for collecting, indexing, and correlating data from various sources, such as logs, events, and metrics, in real-time.

- Splunk is widely used for various purposes, including IT operations, monitoring and troubleshooting IT infrastructure, security, business analytics etc.

> - About
> 
>   - **Data Analysis Platform**: Splunk is a versatile platform designed for analyzing machine-generated data, offering a centralized solution for data monitoring and searching.
> 
>   - **Real-time Processing**: It provides real-time processing capabilities, allowing users to monitor and analyze data as it is generated.
> 
>   - **Log Management**: Splunk is commonly used for log management, enabling organizations to collect, index, and correlate log data from various sources.
> 
>   - **Versatility**: Splunk's flexibility makes it applicable to a wide range of use cases, including IT operations, security, and business analytics.
> 
>   - **Search Language**: Splunk employs a powerful search language that facilitates complex queries for extracting meaningful insights from data.
> 
>   - **Visualization**: The platform supports the creation of visualizations to represent data trends and patterns, enhancing the understanding of information.
> 
>   - **Machine Learning Integration**: Splunk integrates machine learning and AI capabilities for advanced analytics, including anomaly detection and predictive analytics.
> 
>   - **Security Information and Event Management (SIEM)**: Splunk is widely used as a SIEM solution, helping organizations monitor and respond to security incidents.
> 
>   - **Compliance Reporting**: Splunk aids in compliance reporting by aggregating and analyzing relevant data, helping organizations adhere to regulatory requirements.
> 
>   - **Extensibility**: Splunk's architecture allows for the development of custom apps and integrations, making it adaptable to unique organizational needs.


***

## 2) Introduction to SPLUNK

- **Splunk** provides a **centralized platform** for **monitoring** and **analyzing** data. 

- Users can ingest data from different sources, search through it using a powerful **query language**, create **visualizations**, and gain valuable insights. 

- It offers solutions for IT operations, security information and event management (**SIEM**), business analytics, and more.

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/d8e9e2d0-c513-4c79-8862-02050c485942)

- Filtering the Searches
  - In filters we can use terms of keywords.
  - Not case sensitive.
  - Booleans can be used [Parenthesis() should be used].

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/da133a31-c5b9-4497-b00c-5112e1045650)
![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/5af00d47-5212-418f-9933-d0023d6457e4)

- Event Action is also Available

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/32501423-897a-497c-917b-9cb28a5f39e6)

- Hosts Available

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/ae225a26-ce8a-4f3e-83ee-46984af2fce6)
![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/7293762d-1ec3-43c8-9f1e-83ccbc9b5570)


> - About
> 
>   - **Centralized Platform**: Splunk serves as a centralized platform for collecting, indexing, and analyzing data from diverse sources.
> 
>   - **User-Friendly Interface**: The platform offers an intuitive interface that allows users to navigate and interact with data easily, can also filter for easy use and save time.
> 
>   - **Customizable**: Splunk is highly customizable, allowing users to configure settings, create dashboards, and define data inputs according to their requirements.
> 
>   - **Integration Capabilities**: It integrates seamlessly with various data sources, applications, and external systems.
> 
>   - **Data Ingestion**: Users can ingest data from logs, applications, databases, cloud services, and more, providing a comprehensive view of the entire infrastructure.
> 
>   - **Search and Reporting**: Splunk's search and reporting functionalities empower users to extract valuable information and generate reports for analysis.
> 
>   - **Enterprise-Ready**: Splunk is designed to meet the needs of large enterprises, providing scalability and high-performance capabilities.
> 
>   - **Role-Based Access Control**: It offers role-based access control, allowing organizations to manage user permissions and access to data.
> 
>   - **Community and Support**: Splunk has a vibrant community and offers support resources, including documentation, forums, and training.
> 
>   - **Regular Updates**: Splunk regularly releases updates and new features, ensuring that users have access to the latest capabilities and improvements.


***

## 3) Using Fields

- In Splunk, **FIELDS** are **key pieces** of information **extracted** from the **raw data**. 

- **Users** can define fields using regular expressions or other extraction methods. 

- Fields make it **easier** to analyze and visualize specific elements within the data, allowing users to focus on relevant information during searches and reporting.

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/1c75a2a4-8c89-479a-8284-047848b7608c)
![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/9960b72f-e44e-4bd1-8b2c-83bd267205a6)


> - About
>   
>   - **Field Extraction**: Splunk allows users to extract specific fields from raw data using regular expressions or other extraction methods.
> 
>   - **Field Types**: Fields can represent different types of information, such as strings, numbers, or timestamps.
>
>   - **Search Optimization**: Defining fields facilitates more efficient searches, allowing users to focus on specific elements within the data.
>
>   - **Field Aliasing**: Users can create aliases for fields, making it easier to work with and reference specific pieces of information.
> 
>   - **Automatic Field Discovery**: Splunk can automatically discover fields during data ingestion, simplifying the process of working with new data sources.
> 
>   - **Field Extraction Configuration**: Users can configure field extraction settings based on the structure and format of the data.
> 
>   - **Field Transformation**: Splunk supports field transformations, allowing users to modify field values during the extraction process.
> 
>   - **Field-level Security**: Security settings can be applied at the field level, controlling access to sensitive information.
> 
>   - **Field Extracted Statistics**: Users can perform statistical analysis and reporting on the extracted fields.
> 
>   - **Documentation and Validation**: Splunk provides documentation and tools to validate and troubleshoot field extraction configurations.


***

## 4) Introduction to Dashboard

- **Dashboards** in Splunk provide a visual representation of data through charts, tables, and other graphical elements. 

- Users can customize dashboards to display key metrics and trends, providing a quick and centralized view of the information that matters most to them. 

- **Dashboards** are useful for monitoring and decision-making.

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/4b316b1c-4b9c-4b7a-a4ee-560c315f11fc)

- Creating NEW Dashboard

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/0fccaf65-e946-49d7-9f9b-07263f544d10)

- Customizable

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/a2237320-b519-4aa3-839c-835aaef5c8fe)


> - About
> 
>   - **Visual Representation**: Dashboards provide a visual representation of data through charts, graphs, and tables.
> 
>   - **Customization**: Users can customize dashboards to display relevant metrics and KPIs based on their specific needs.
> 
>   - **Real-time Updates**: Dashboards can be configured to update in real-time, providing live insights into changing data.
> 
>   - **Widgets and Panels**: Dashboards are composed of widgets and panels, allowing users to organize and present data in a structured manner.
> 
>   - **Interactive Elements**: Users can include interactive elements in dashboards, such as drilldowns and filters, to explore data in more detail.
> 
>   - **Data Correlation**: Dashboards facilitate the correlation of data from different sources, providing a holistic view of information.
> 
>   - **Shareability**: Users can share dashboards with colleagues or stakeholders, promoting collaboration and decision-making.
> 
>   - **Alert Integration**: Dashboards can integrate with alerts, allowing users to receive notifications based on specific dashboard conditions.
> 
>   - **Geospatial Visualization**: Splunk supports geospatial visualization, enabling the mapping of data to geographical locations.
> 
>   - **Accessibility**: Dashboards are accessible through web browsers, making it convenient for users to view and interact with data from various devices.


***

## 5) Scheduling Reports and Alerts

- Splunk allows users to **schedule reports** and **set up alerts** based on **predefined** **conditions**. 

- **Scheduling reports** automate the generation and distribution of reports at specified intervals. 

- **Alerts** can be configured to notify users or take automated actions when specific conditions are met, enhancing proactive monitoring and response capabilities.

- Report

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/104084d9-af80-496d-8bef-f128c9a69ce5)

- View Report (Newly Created)

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/f2b3f7ea-4837-4195-b900-22d9918d8128)


- Edit Scheduling

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/6c2eab6c-834c-43b4-9370-2e3cc7b65823)

- Triggers Every Week on Highest Priority

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/90046a89-2708-447e-96c7-2ae6ec4bc55f)

- Alert

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/88faf8ae-d2e0-4ab6-a42b-20ee6390d375)

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/6bbf2d1f-2ce2-4f58-a963-129bb4d60571)

- Searches, Reports and Alerts (will be saved here, as of now they are not saved)

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/7d3f6df0-7c4b-4214-8448-def1f6e0c251)


> - About
> 
>   - **Automated Reporting**: Users can schedule reports to be generated automatically at specified intervals, streamlining the reporting process.
>  
>   - **Report Formats**: Reports can be generated in various formats, including PDF and CSV, for easy sharing and distribution.
> 
>   - **Recipient Management**: Reports can be sent to specific recipients or distribution lists, ensuring that relevant stakeholders receive the necessary information.
> 
>   - **Customizable Alerts**: Alerts can be customized based on specific conditions, such as threshold breaches or patterns in the data.
> 
>   - **Notification Channels**: Alerts can trigger notifications through various channels, including email, SMS, or integration with third-party tools.
> 
>   - **Escalation Policies**: Users can define escalation policies for alerts, ensuring that critical issues are addressed promptly.
> 
>   - **Integration with Incident Response**: Alerts can be integrated with incident response processes for proactive problem resolution.
> 
>   - **Silencing and Snoozing**: Users can silence or snooze alerts temporarily to avoid unnecessary notifications during planned maintenance or known issues.
> 
>   - **Historical Alert Data**: Splunk retains historical alert data, allowing users to review and analyze past alert occurrences.
> 
>   - **Automation**: Splunk supports automated actions in response to alerts, reducing the need for manual intervention in certain scenarios.


***

## 6) Visualization 

- Splunk offers a variety of **visualization options**, including **charts**, **graphs**, **maps**, and **tables**. 

- Users can create visual representations of their data to better understand **trends**, **patterns**, and **anomalies**. 

- **Visualization** plays a crucial role in **conveying** insights and making data more accessible to a wider audience.

- Generating Map (using iplocation)

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/33d9e7f3-77ff-4151-b761-84066142c1b8)


> - About
> 
>   - **Chart Types**: Splunk supports various chart types, including line charts, bar charts, pie charts, and more, for diverse visualization needs.
> 
>   - **Dynamic Dashboards**: Visualizations can be embedded in dynamic dashboards for a comprehensive and interactive view of data.
> 
>   - **Time Series Visualization**: Splunk excels in time-series data visualization, allowing users to analyze trends and patterns over time.
> 
>   - **Custom Coloring and Styling**: Users can customize the appearance of visualizations, including color-coding and styling options.
> 
>   - **Overlaying Data**: Splunk enables the overlaying of multiple data sets on a single visualization for comparative analysis.
> 
>   - **Thresholds and Annotations**: Users can set thresholds and add annotations to visualizations, highlighting significant data points.
> 
>   - **Drilldown Capabilities**: Visualizations support drilldown capabilities, allowing users to explore detailed data by clicking on specific elements.
> 
>   - **Data Labeling**: Users can add data labels to visualizations, providing context and clarity to the displayed information.
> 
>   - **Statistical Analysis**: Splunk visualizations can display statistical measures such as averages, sums, and percentiles.
> 
>   - **Exporting Visualizations**: Visualizations can be exported for use in reports, presentations, or external documentation.


***

## 7) Getting Data In

- **Getting data into Splunk** involves the process of **ingesting** and **indexing data** from various sources. 

- Splunk supports **multiple** data input methods, including **file monitoring**, **APIs**, and **forwarders**. 

- **Users** can **configure** data inputs to ensure that the **relevant** information is collected and available for analysis within the platform.

![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/33340907-9490-40dd-8e64-3c62782ee9d9)
![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/f13396a3-0ca8-4d59-89ab-aad0fecd6030)
![image](https://github.com/NANDITHA90/CYBER-LAB-2.1/assets/85455463/bf09cc98-e87c-433f-9bb2-67cc18d6dbe0)


> - About
> 
>   - **Data Input Methods**: Splunk supports various data input methods, including file monitoring, APIs, scripted inputs, and forwarders.
> 
>   - **Universal Forwarder**: The Splunk Universal Forwarder is a lightweight agent for forwarding data to a Splunk instance.
> 
>   - **Data Input Configuration**: Users can configure data inputs to specify the type and format of the data being ingested.
> 
>   - **Data Source types**: Splunk assigns source types to incoming data, helping to categorize and structure the information.
> 
>   - **Indexing and Punctuation**: Splunk indexes ingested data, enabling fast and efficient search capabilities.
> 
>   - **Source and Host Information**: Data inputs can include source and host information, providing context for the origin of the data.
> 
>   - **Event Parsing**: Splunk parses events during data ingestion, extracting relevant fields for better search and analysis.
> 
>   - **Forwarding and Clustering**: Data forwarding and clustering configurations support distributed and scalable data collection.
> 
>   - **Data Onboarding Apps**: Splunk provides apps for specific data sources, streamlining the onboarding process for common integrations.
> 
>   - **Data Preview and Validation**: Users can preview and validate data during the onboarding process to ensure accurate indexing and extraction.


***

## 8) Splunk Enterprise licensing

- Splunk offers different licensing options for its enterprise version, which may include features such as distributed search, advanced clustering, and premium apps.

- Licensing is typically based on the volume of data ingested or the number of users.

- Splunk provides flexibility to choose the licensing model that best fits the organization's needs.

> - About
> 
>   - **Licensing Models**: Splunk offers various licensing models, including volume-based licensing (based on data ingestion) and user-based licensing.
> 
>   - **Free and Paid Versions**: Splunk provides a free version with limitations and paid versions (Splunk Enterprise) with additional features and capabilities.
> 
>   - **Enterprise Features**: Paid versions of Splunk include enterprise features such as distributed search, high availability, and advanced clustering.
> 
>   - **License Pools**: Organizations can create license pools to manage and allocate licenses based on different criteria.
> 
>   - **License Master**: The License Master is a component in distributed environments responsible for managing and distributing licenses.
> 
>   - **Enforcement and Monitoring**: Splunk enforces license limits and provides monitoring tools to track license usage.
> 
>   - **License Compliance**: Organizations need to ensure compliance with their Splunk licensing agreement to avoid disruptions.
> 
>   - **Trial and Evaluation**: Splunk often offers trial or evaluation versions, allowing organizations to assess the platform's suitability before committing to a paid license.
> 
>   - **Capacity Planning**: Organizations must consider capacity planning to determine the appropriate licensing level based on data volume and user requirements.
> 
>   - **License Support and Renewals**: Splunk licenses typically include support, and organizations need to renew licenses to maintain access to updates and support services.



















