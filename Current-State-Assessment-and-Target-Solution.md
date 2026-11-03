**Current setup**

1. DC and DR in UK connecting to Prisma Access using service connection
1. Sites across the globe connecting to Prisma Access using remote network
1. Cisco router is the perimeter device at locations, where the remote network and/or service connection terminate
1. Cisco catalyst switches 9200 and 9300 are used for access layer
1. Cisco catalyst switches 9500 are used for distribution layer
1. Cisco 3802 AP along with WLC or EWC used for WiFi
1. Guest SSID traffic are routed via RN for policing
1. Cisco ISE for authentication - TACACS, RADIUS

**Proposed Solution**

1. Replace Cisco router with MX appliances
1. Convert catalyst switches to  Meraki-managed mode
1. Replace Cisco APs with Meraki MR APs
1. Manage all components (MX, MR and Switches) from Meraki dashboard
1. Cisco Access Manager for authentication