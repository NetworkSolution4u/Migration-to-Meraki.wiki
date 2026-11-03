**Current setup**

DC and DR in UK connecting to Prisma Access using service connection
Sites across the globe connecting to Prisma Access using remote network
Cisco router is the perimeter device at locations, where the remote network and/or service connection terminate
Cisco catalyst switches 9200 and 9300 are used for access layer
Cisco catalyst switches 9500 are used for distribution layer
Cisco 3802 AP along with WLC or EWC used for WiFi
Guest SSID traffic are routed via RN for policing
Cisco ISE for authentication - TACACS, RADIUS

**Proposed Solution**

Replace Cisco router with MX appliances
Convert catalyst switches to  Meraki-managed mode
Replace Cisco APs with Meraki MR APs
Manage all components (MX, MR and Switches) from Meraki dashboard
Cisco Access Manager for authentication