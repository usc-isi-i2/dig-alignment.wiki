## Running DIG Oozie workflows

INGEST phase.  In general you probably will only need to do this when a data source is first introduced.  These workflows extract from the database into HDFS avro files.  Most of these depend on the main dataset.  You will be prompted for a dataset parameter when running this, and it works best to use the same one that is embedded into the ingest workflows. All these workflows can be run in parallel, although database throughput may limit.
* ingest--<DATASET>--ads: populates /user/worker/ingest/<DATASET>
* ingest--<DATASET>--ads_attributes: etc.
* ingest--<DATASET>--images
* ingest--<DATASET>--stanford_email
* ingest--<DATASET>--stanford_names
* ingest--<DATASET>--stanford_locations
* ingest--<DATASET>--stanford_phones
* ingest--exch--exch

KARMA-UPDATE.  Run the workflow update-karma-home.zip if any Karma models have changed.

PROCESS phase.  In this context, "process" indicates application of the karma model, resulting in a sequence file.  Currently, we are using files with the "2015" tag added.  Among other things this means we are using only a single final reduce step.  Will prompt for a dataset parameter (as in INGEST) and a trial parameter, so you may run the same dataset multiple times keeping all results.  Typically I use something like test01/test02, devel01/devel02..., final01/final02, etc.
* process-ads-main-2015: generates ads_main in /user/worker/process/<DATASET>/<TRIAL>/ads_main
* process-ads-2015: generates ads_address, ads_age, ads_email, ads_gender, ads_phone, ads_website: etc.
* process-ads-attr-main-2015: generates ads_attr_main
* process-ads-attr-phone-rate-2015: generate ads_attr_phone, ads_attr_rate
* process-images: generates images
* process-stanford-extractions: generates stanford_email, stanford_names, stanford_address (not locations), * stanford_phone (not phones)

COORDINATE phase.  In this context, "coordinate" indicates using reduce to join together over the url.  As before, prompts for dataset and trial parameters.
* coordinate-2015: writes to /user/worker/coordinate/<DATASET>/<TRIAL>

PUBLISH phase.  In this context, "publish" indicates writing data to elasticsearch.
* create the index dataset-${DATASET}-${TRIAL} in Elastic Search
* publish-2015: As before, prompts for dataset and trial parameters.  Will write to an ES index resource dataset-${DATASET}-${TRIAL}/page.

Notes:


The HUE interface is at http://karma-dig-service.cloudapp.net:55320/about/

Amandeep has a set of workflows which use different naming conventions and which are less parameterized.

Sometimes Hue gets confused about permissions.  This can manifest itself as your being unable to run or edit someone else's shared workflow, or getting an error about permissions, especially of Trash folders, when you do so.  Sometimes exiting HUE and relogging in works.  Often you need to log into the cluster and manually adjust the permissions of the folder or file in question, using a command such as 

```sudo -u hdfs hadoop fs -chmod -R g+rwx /user/hue/oozie/workspaces/```

In a pinch I have resorted to opening the workflow and copying it field by field into one which I have editing privileges on.  One could imagine that there is a file corresponding to the workflow which could have its permissions adjusted, but my reading suggests instead that the workflows are stored in a database only.