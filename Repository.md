# Branches
`master` and `develop` should be self-explanatory branches. `poc-mod` is built for a current POC which needs a list of current bad domains (use is limited to `to_file_parser.py`).
# Files in src
**domain_processor.py:** Tags untagged domains using Autofocus. Safe to interrupt and resume at will.

**interval_calculator.py:** Calculates residence/reinsert intervals. Safe to interrupt and resume at will. 

**notes_parser.py:** Downloads only the latest notes, then parses all downloaded notes. It is mostly safe to interrupt this script, as long as the actual download has happened.

**pandorica.py:** Runs the entire pipeline. In general, avoid running this script and use Jenkins so that logs persist in Jenkins.

**scraper.py:** Don't run directly--contains the engtools scraper class which you can include in other things.

**setup.py:** Don't run directly--allows the src directory to be `pip install`ed.

**to_file_parser.py:** Built for the POC team. Downloads the latest version notes off the firewall and parses out a subset of the added domains to a text file. None of this interacts with Elasticsearch.