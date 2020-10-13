Thanks to https://github.com/corodrigues


The purpose of these scripts is to sync the field 'state': sc_task, sc_req_item, and the field 'request_state': sc_request.


I assumed that the catalog item is using the Flow instead of Workflow. May works, but I didn't test. 

For the scripts to work correctly, some modifications must be made in the Flow of each catalog item.

For each catalog item with SCTASK, the flow has to be analyzed following each one of the premises below:

 - An action of the kind 'Update Record' should be added at the end of ALL STASK(s). It's can be replaced by adding the stage 'Completed' on the flow instead;
 - If the SCTASK doesn't have the checkbox 'wait' checked, it's needed to add a 'Wait for Condition' action.
 


**Action (Updated Record):**
   - Action: Update record
   - Record: Trigger -> Requested Item Record
   - Table: sc_req_item
   - Fields: Stage | Completed

**Action (Wait for a Condition):**
   - Record: (drag and drop the sctask)
   - Table: sc_task
   - Conditions: Active is false

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

### FLOW example with 4 tasks with the 'WAIT' checkbox checked
[[https://github.com/almeidaerica/SNOW/blob/master/Business Rules/Sync states in records - Catalog Item/Images/image_example_flow_1.png|alt=example flow 1]]

&nbsp;
&nbsp;
&nbsp;



### FLOW example with 3 tasks with the action number 2 (Create catalog task) with the 'WAIT' checkbox unchecked
[[https://github.com/almeidaerica/SNOW/blob/master/Business Rules/Sync states in records - Catalog Item/Images/image_example_flow_2.png|alt=example flow 2]]

&nbsp;
&nbsp;
&nbsp;

### FLOW example SCTASK action with the 'WAIT' checkbox checked
[[https://github.com/almeidaerica/SNOW/blob/master/Business Rules/Sync states in records - Catalog Item/Images/image_sctask_example_flow.png|alt= SCTASK Action example]]

&nbsp;
&nbsp;
&nbsp;

### FLOW example Update Record action
[[https://github.com/almeidaerica/SNOW/blob/master/Business Rules/Sync states in records - Catalog Item/Images/image_updated_record_action_example_flow.png|alt= Update Record Action example]]

&nbsp;
&nbsp;
&nbsp;

### FLOW example Wait For Condition action
[[https://github.com/almeidaerica/SNOW/blob/master/Business Rules/Sync states in records - Catalog Item/Images/image_wait_for_condition_action_example_flow.png|alt= Wait For Condition Action example]]