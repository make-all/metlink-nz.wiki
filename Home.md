# What is this, is it for me?
This is a Home Assistant integration for Metlink, Wellington's public transport provider.

If you do not use Home Assistant, this is not for you.
If you are not living in Greater Wellington, New Zealand, this is probably not for you.

# Is it Official?
This integration is not officially supported by Metlink or the Greater Wellington Regional Council.  It has been made by a private individual on a voluntary basis, using the Open Data API provided by GWRC for the purpose.

# How many stops can I track before I need to pay for data use?

Currently the Metlink API is free to access with no limitations stated, and no commercial license terms published, though there is a hint in the developer site that limits are present.  If in future limits are put in place, it may limit the number of stops you can add, or even stop returning results for a single stop part way through the day/week/month or whatever period they limit the usage over.  If this happens, it may be necessary to reduce the frequency of updates, which may make the realtime data less useful.  I will try to keep the integration usable under a free limit for at least one stop.

# How do I use it?

Add the integration using HACS or by manual installation.  If you need help with manual installation, then [HACS](https://hacs.xyz/docs/installation/installation/) has very good installation instructions.

Currently this repository has not yet been submitted for inclusion in the HACS default index.  So you need to add the repository to HACS before it will show up as an installable integration. On the Integrations page of HACS, click the three vertical dot menu icon in the top right corner.  In the menu, select `Custom Repositories`.  In `Add custom repository URL`, enter `https://github.com/make-all/metlink-nz`.  For `Category`, select `Integration`.

The Metlink integration should then show up in the HACS Integrations list.

After installing and restarting Home Assistant, go into the `Configuration` screen and select `Integrations`.  Click the `+ Add Integration` button, and search for "Metlink".

![Integration](../images/integration.png)
