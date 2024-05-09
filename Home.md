Welcome to the automotive-iot wiki!

Background
* ISO/SAE 21434 requires threat analysis and risk assessment (TARA) process for vehicles/components
* TARA includes attack path analysis to identify paths an attacker may take to realize a threat scenario
* A tailorable vehicle-focused attack path library can be used by OEMs and Suppliers to quickly select and model attacks against threat scenarios

What are we building:
* Library of attack paths/trees tailored to Connected and Automated Vehicles (CAV) and mapped to specific damage scenarios. 
* Attack paths consistent with inputs required for threat analysis and risk assessment process and in line with ISO/SAE Work Product (WP)-15-05
* Attack paths developed in machine-readable format for potential use in attack simulations; aligned with MITRE attack flow notation. 
* Integration of attack path analysis into threat analysis and risk assessment package
* Attack paths developed based on (1) review of known exploits and (2) theoretical exploits


See Issues for attack flows.

Automotive Cloud Systems/Services

OTA Update services
Cloud-based analytics/machine learning
Vehicle geolocation services
Cloud-based telematics /vehicle health monitoring services
Usage-based insurance data processing services
Cloud-based vehicle monitoring and diagnostics
Fleet Management Systems
Stolen Vehicle Tracking and Assistance
In-Vehicle Connectivity and Hotspot Services (??)
Emergency Assistance Services
Remote Vehicle Access
Remote Vehicle Control (e.g., Vay)
User experience customization services
Navigation and infotainment services 
Electronic data recorder (EDR) data storage and analysis services
Insurance monitoring (UBI, driver behavior) services 

Cloud Infrastructure Services for Automotive Integration

Cloud APIs / Brokers/ message handling systems
Security Services 
Cloud Registration Services
Cloud Databases and warehouses
Cloud identity services
Cloud certificate and key management services
Cloud processing (e.g., lambda, etc) 
Cloud compute (ec2, etc)
Cloud HSMs
ML processing 
IoT Hubs/ Device Management Systems

Automotive2Cloud Interfaces

OTA Update Interface
User authentication interface
Payment processing interface
Data analytics interface
Reporting interface
Cloud-to-infrastructure interfaces (should we also focus on ITS infrastructure, supporting things like edge compute, etc)
Inter-cloud interfaces (cloud-to-cloud)
Nav interfaces/ location sharing/services interfaces – exchanging real-time GPS data for nav/traffic updates/location-based services…
Vehicle remote control interfaces – e.g., vay
Diagnostics reporting interfaces
Etc…

Automotive Data Stored in Cloud
System and operation data
Maintenance records
Operational metrics
Charging/Fueling data
User data
User preferences and settings
Infotainment usage data
Vehicle Application-specific telemetry
Customer profiles/information 
Environmental data
Weather
Roadway conditions
Traffic pattern data
V2X Logging data
Navigation data
Map updates
Route data
Real-time traffic data
Diagnostics data
Sensor data (perhaps?)
Firmware
Software
Security data
Certificates
Keys (sometimes)
Trust anchors /updates
Insurance data
Driver pattern data
Incident data
Usage-based insurance metrics (for billings)
Electronic Data Recorder (EDR) type data
Crash signature data
Post-crash data
Vehicle system status
Commercial driver monitoring data
Hours of service logs
Fuel efficiency data
Vehicle inspection reports
Driver identification data
Incident reports
Cargo and load data
Real-time location tracking



