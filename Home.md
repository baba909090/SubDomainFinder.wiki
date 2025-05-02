SubDomainFinder is a Python-based subdomain enumeration tool that combines data from both active and passive sources. It's designed for bug bounty hunters, penetration testers, and anyone looking to map the attack surface of a target domain.

****Gathers subdomain information from:****
Subfinder
crt.sh
CertSpotter

**Resolves domains using**
dnsx :- https://github.com/projectdiscovery/dnsx

**Probes live web services using** 
httpx :- https://github.com/projectdiscovery/httpx

**Architecture & Flow**
          [subfinder]
             ↓
          [crt.sh]
             ↓
        [CertSpotter]
             ↓
     ┌───────────────┐
     │ Combined list │
     └───────────────┘
             ↓
        [dnsx] for DNS resolution
             ↓
       [httpx] for HTTP probing

** Output Structure**
results_example.com/
├── subfinder.txt        ← Passive from Subfinder
├── crtsh.txt            ← Passive from crt.sh
├── certspotter.txt      ← Passive from CertSpotter
├── all.txt              ← Combined and deduplicated
├── resolved.txt         ← DNS-resolved subdomains
└── active_http.txt      ← Live HTTP services
