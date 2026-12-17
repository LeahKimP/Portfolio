The ActiveCampaign importer will make requests through the [Pipedrive persons API](https://developers.pipedrive.com/docs/api/v1/Persons#getPersons%7Chttps://developers.pipedrive.com/docs/api/v1/Persons#getPersons%7Csmart-link). After each request, we record the number of results returned. On the next request, we pick back up at the number we left off at.

This option syncs contacts to your ActiveCampaign account. Each contact will have the tags listed above on their profile records. This integration does not add contacts to a list. 

### How syncing works
The sync runs every 30 minutes. When configuring the integration, choose one of the following options:
- Import contacts and auto import new contacts in the future
- Import contacts and not auto import new contacts


The sync does not automatically push updates made to contacts in Pipedrive if they've already been synced.

To sync updates made to contacts in Pipedrive, use the "Restart" button. This button is available on the Pipedrive app page as soon as the integration is connected.

In addition, you will need to use the “Restart” button when any change to the filter or the contacts occurs that would exclude them from the filter, such as deletions. This could cause the start number to exclude results.

Once clicked, the integration will scan Pipedrive for updates starting with the first row and will run every 30 minutes.
