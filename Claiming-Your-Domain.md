To claim your domain, simply create a file in the [`/zone`](https://github.com/moderntld/.o/tree/master/zone) folder in this repository named after your domain, and include the records you wish to have added in typical BIND format. See [`/zone/moderntld`](https://github.com/moderntld/.o/blob/master/zone/moderntld) to view `moderntld.o`'s zone.

We **highly** recommend setting custom external nameservers instead of putting your A, AAAA, CNAME, etc. records in this repository! Changes to files in this repo are subject to a relatively long Pull Request process, whereas if you use your own external nameservers, you can make changes to your domain instantly!

## Example Scenarios

### External Nameservers

Say you want to register `example.o`. You have two nameservers already setup on another domain you own, `ns1.example.libre` and `ns2.example.libre`.

1. [Create a file](https://github.com/moderntld/.o/new/master/zone) in the `/zone` directory either on GitHub.com's web editor, or in a local copy of this repository. Name it `example` (not `example.o` and not some other name!) to match your domain.

2. Add the following two lines to your file. These lines follow the standard format for BIND9 zone records:
   ```
   example  IN  NS  ns1.example.libre.
   example  IN  NS  ns2.example.libre.
   ```
   The first part of each line, `example`, should match your domain name. You should never put anything other than your domain name at the beginning of each line. `IN NS` indicates the lines are nameserver records. Finally, `ns1.example.libre` indicates your external nameserver's hostname.

3. Submit your changes in a pull request! If you created your file online the GitHub.com web editor, this is easy! Just click the green "Propose new file" button at the bottom of the page:

   ![In the GitHub Web Interface after creating your file, click "Propose new file"](https://s3.wasabisys.com/aragon-drop/2019-03-23-github-propose-new-file.png)