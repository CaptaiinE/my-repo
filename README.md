

​1. ASN Enumeration (Autonomous System Numbers)
​Large companies often own their own blocks of IP addresses. Finding their ASN reveals all IPs routed to them.
​Manual Search: Use bgp.he.net and search the target company name.
​CLI Tools: asnlookup, amass intel -org "Company Name"
​Goal: Compile a list of CIDR ranges (e.g., 192.168.0.0/24) to feed into port scanners later 

2. Reverse WHOIS
​Pivoting off domain registration data to find other domains registered by the same person or email.
​Pivots: Registrant Email, Registrant Name, Phone Number.
​Services: Whoxy.com, ViewDNS.info, DomainTools.
​Watch Out: Many companies use WHOIS privacy now. Look for historical WHOIS data from before privacy was enabled

​3. Corporate Profiling (Acquisitions & Mergers)
​A newly acquired startup usually has weaker security than the parent company.
​Resources: Crunchbase, Wikipedia, SEC EDGAR filings (for public companies).
​Action: Verify if the acquired companies are explicitly listed as in-scope in the bounty program brief

don't know what it is 
4.Reverse Tracking (Analytics & Favicons)
​Finding distinct domains that share the same web master codes or branding.
Google Analytics / AdSense: Search for shared UA-XXXXX or pub-XXXXX IDs using BuiltWith or SpyOnWeb.
Favicon Hashing: Calculate the MurmurHash of the company's favicon and search Shodan (http.favicon.hash:<hash>) to find other servers hosting the same icon.


Actionable Checklist
​for new target:Actionable Checklist
​[ ] Read the program brief: Are acquisitions explicitly in-scope?
​[ ] Search company name on Crunchbase for subsidiaries.
​[ ] Search company name on bgp.he.net for ASNs/IP blocks.
​[ ] Perform Reverse WHOIS on known target emails.
​[ ] Run amass intel on the primary domain.
​[ ] Check primary site for Google Analytics ID and reverse search.
[ ] Compile all discovered root domains (company-a.com, company-b.com).
[ ] Feed new root domains into the vertical recon (subdomain enumeration) pipeline.

