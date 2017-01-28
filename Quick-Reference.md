# Quick Reference

Aoga is highly scalable, access API endpoints over HTTP or HTTPS protocol, accessible via `https://[your_server_domain]:[aoga_port]` address. Configuration is possible in `my-configuration.yml` [file](asd).



## Objects

| URL                                | HTTP method | Functionality                                      |
|------------------------------------|-----------|----------------------------------------------------|
| `/classes/<objectName>`            | POST      | [Creating Objects](#objects-creating-objects)      |
| `/classes/<objectName>/<objectId>` | GET       | [Retrieving Objects](#objects-retrieving-objects)  |
| `/classes/<objectName>/<objectId>` | PUT       | [Updating Objects](#objects-updating-objects)      |
| `/classes/<objectName>`            | GET       | [Queries](#queries)                                |
| `/classes/<objectName>/<objectId>` | DELETE    | [Deleting Objects](#objects-deleting-objects)      |


