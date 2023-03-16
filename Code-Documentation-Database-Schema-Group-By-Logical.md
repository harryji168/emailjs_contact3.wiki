## <a name="top">The Capiche Core encompasses **85** tables within its database.</a>

Group alphabetically:

<a href="#a">A:4</a>, <a href="#b">B:3</a>, <a href="#c">C:6</a>, <a href="#d">D:5</a>, <a href="#e">E:4</a>, <a href="#f">F:8</a>, <a href="#g">G:1</a>, <a href="#i">I:3</a>, <a href="#l">L:1</a>, <a href="#m">M:1</a>, <a href="#n">N:2</a>, <a href="#p">P:5</a>, <a href="#q">Q:2</a>, <a href="#r">R:5</a>, <a href="#s">S:10</a>, <a href="#t">T:6</a>, <a href="#u">U:2</a>, <a href="#w">W:2</a>

Group logical:

<a href="#participants">Participants: 11</a>, <a href="#issuers">Issuers: 13</a>, <a href="#offerings">Offerings: 20</a>, <a href="#subscriptions">Subscriptions: 6 </a> { <a href="#questionnaire">Questionnaire: 5</a>, <a href="#documents">Documents: 7</a>, <a href="#payment">Payment: 6</a>, <a href="#closingtasks">Closing Tasks: 3</a> }, <a href="#finders">Finders: 7</a>, <a href="#system">System: 5</a>

## The database of Capiche Core also encompasses

#### **1** views</a>

<a href="#viewsparticipants">Participants: 1</a>

#### **3** Stored Procedures</a>

<a href="#proceduressubscriptions">Subscriptions: 1 </a>, <a href="#Proceduresfinders">Finders: 1</a>, <a href="#Proceduressystem">System: 1</a>

####  **14** Functions</a>

<a href="#functionsparticipants">Participants: 3</a>, <a href="#functionsissuers">Issuers: 1</a>, <a href="#functionsofferings">Offerings: 3</a>, <a href="#functionssubscriptions">Subscriptions: 3 </a> {<a href="#functionsclosingtasks">Closing Tasks: 1</a> }, <a href="#functionsfinders">Finders: 2</a>, <a href="#functionssystem">System: 2</a>



***
# Tables

## <a name="a">A:4</a> <a href="#top">&uarr;</a>

 
"accredited_investor_choices": '25' (<a href="#questionnaire">Questionnaire</a>) Contains info on accredited investor choices w/name, description, & flag indicating usage by individual/non-individual subscribers.

"agreement_templates": '469' (<a href="#documents">Documents</a>) Stores agreement templates for finders, subscribers, risk acknowledgment, and exercise warrants w/type, ID, default status, usage time, and master ID.

"app_config": '3' (<a href="#system">System</a>) Holds configuration info for the app.

"audit_logs": '280272' (<a href="#system">System</a>) Stores audit log info with columns for log time, user, action, and affected records.
 



## <a name="b">B:3</a> <a href="#top">&uarr;</a>


"bernard_messages":'59' (<a href="#payment">Payment</a>) Stores messages sent via system w/columns for message ID, queue, message, visibility, and sent time.

"bernard_queues": '0' (<a href="#payment">Payment</a>) Lists all available queues in system w/column for queue name.

"business_corporations_acts": '15' (<a href="#issuers">Issuers</a>) Contains info about businesses/corporations w/id and name columns.




## <a name="c">C:6</a> <a href="#top">&uarr;</a>


"certificate_instructions": '369' (<a href="#offerings">Offerings</a>) Stores certificate info w/ID, name, middle names, entity type, and additional data, along w/contact info foreign key.

"certificates": '0' (<a href="#offerings">Offerings</a>) Contains certificate info w/ID, name, creation time, and additional data.

"ci_sessions": '453' (<a href="#system">System</a>) Stores user session info w/ID, session data, last activity, and IP address.

"contact_info": '1957' (<a href="#participants">Participants</a>) Holds contact info for persons/organizations/representatives w/city, address, phone, email, website, and social media links.

"corporate_details": '48' (<a href="#issuers">Issuers</a>) Contains org's corporate details w/info about shareholders agreements and private issuers.

"country": '249' (<a href="#participants">Participants</a>) Contains country info w/code and name.




## <a name="d">D:5</a> <a href="#top">&uarr;</a>

"default_offering_settings": '10' (<a href="#offerings">Offerings</a>) Contains default offering settings for orgs w/tax credits, direct payments, and interac payments info.

"disclosed_principals": '28' (<a href="#Subscriptions">Subscriptions</a>)  Holds disclosed principals info in subscriptions w/subscription, participant, and representative data.

"document_templates": '25379' (<a href="#documents">Documents</a>) Stores document templates w/id, title, body, last modified date/time, and generated body.

"documents": '1161' (<a href="#documents">Documents</a>) Stores document info w/id, creation date, uploaded status, file name, creator ID, task ID, subscription ID, agreement template ID, offering ID, and participant ID.

"docusign_envelope": '467' (<a href="#documents">Documents</a>) Stores docusign envelope info w/ID, GUID, status, and type (subscription, finder, task).



## <a name="e">E:4</a> <a href="#top">&uarr;</a>

"envelope_document": '480' (<a href="#Documents">Documents</a>) Associates documents with envelopes w/envelope_doc_id and envelope_doc_type attributes.

"exchange_tiers": '3' (<a href="#offerings">Offerings</a>) Defines exchange tiers w/name field.

"exchanges": '3' (<a href="#offerings">Offerings</a>) Defines exchanges w/name and short_name fields.

"exemptions": '11' (<a href="#offerings">Offerings</a>) Defines exemptions for offerings.


## <a name="f">F:8</a> <a href="#top">&uarr;</a>


"finance_types": '8' (<a href="#closingtasks">Closing Tasks</a>) table stores finance type information with name, offering type, and exchange_id fields.

"finder_eligibility": '120' (<a href="#finders">Finders</a>) holds eligibility data for participants in offerings with fields for offering_id, participant_id, is_facilitated, and more.

"finder_issuer_relationship": '85' (<a href="#finders">Finders</a>) stores information on the relationship between finders and issuers in offerings. It includes fields for finder_id, issuer_id, and relationship type.

"finder_relationship_options": '24' (<a href="#finders">Finders</a>)  has options for finder-issuer relationships.

"finder_relationship_options_exchanges": '44' (<a href="#finders">Finders</a>) maps finder relationship options to exchanges.

"finder_status": '0' (<a href="#finders">Finders</a>) stores finder statuses.

"finders_compensation_data": '1144' (<a href="#finders">Finders</a>) has information on finders compensation.

"funding_withdrawal_log": '248' (<a href="#payment">Payment</a>) logs funding and withdrawal transactions.


## <a name="g">G:1</a> <a href="#top">&uarr;</a>


"groups": '2' (<a href="#questionnaire">Questionnaire</a>) stores group information.


## <a name="i">I:3</a>


"issuer_vopay_account_info": '0' (<a href="#Issuers">Issuers</a>)  has issuer Vopay account information.

"Issuer_vopay_accounts": '0' (<a href="#Issuers">Issuers</a>)  stores issuer Vopay account details, with a foreign key to participants table.

"Issuer_withdrawals": '14' (<a href="#Issuers">Issuers</a>) tracks issuer withdrawals with multiple foreign keys to participants, transactions, and subscriptions tables.


## <a name="l">L:1</a> <a href="#top">&uarr;</a>


"login_attempts": '0' (<a href="#System">System</a>)  has login attempts with IP, login, and time fields.


## <a name="m">M:1</a> <a href="#top">&uarr;</a>


"migrations": '0' (<a href="#System">System</a>) tracks version information.


## <a name="n">N:2</a> <a href="#top">&uarr;</a>


"naics": '61' (<a href="#Issuers">Issuers</a>) has NAICS code and title information.

"number_of_employees": '4' (<a href="#Issuers">Issuers</a>) has employee count information.



## <a name="o">O:15</a> <a href="#top">&uarr;</a>

 
### Offering:11   <a href="#top">&uarr;</a>

"offering": '243' (<a href="#offerings">Offerings</a>) stores information about offerings.

"offering_bank_info": '5' (<a href="#offerings">Offerings</a>) has bank offering information.

"offering_closings": '42' (<a href="#offerings">Offerings</a>) has information on offering closings.

"offering_convertible_settings": '4' (<a href="#offerings">Offerings</a>) stores convertible setting information for offerings.

"offering_exemptions": '904' (<a href="#offerings">Offerings</a>) maps offerings to exemptions.

"offering_finders": '159' (<a href="#Finders">Finders</a>) maps offerings to finders.

"offering_jurisdictions": '2380' (<a href="#offerings">Offerings</a>) maps offerings to jurisdictions.

"offering_payment_options": '234' (<a href="#offerings">Offerings</a>) has information on offering payment options.

"offering_proceeds_expenses": '76' (<a href="#offerings">Offerings</a>) stores information on offering proceeds and expenses.

"offering_settings": '164' (<a href="#offerings">Offerings</a>) has information on offering settings.

"offering_tokens": '654' (<a href="#offerings">Offerings</a>) stores information on offering tokens.


###  Organization: 4  <a href="#top">&uarr;</a>


"organization_exchanges": '129' (<a href="#issuers">Issuers</a>) links organizations and exchanges, with exchange information.

"organization_jurisdictions": '449' (<a href="#issuers">Issuers</a>) maps organizations to states.

"organization_share_classes": '148' (<a href="#issuers">Issuers</a>) has information on organization share classes with foreign keys to organizations and share_classes tables.

"organizations": '317' (<a href="#issuers">Issuers</a>) stores information on organizations, with legal name, short name, etc.


## <a name="p">P:5</a> <a href="#top">&uarr;</a>


"participant_view": 'NULL' (<a href="#participants">Participants</a>) displays participant data incl. id, registration, name, type, and more.

"participants": '775' (<a href="#participants">Participants</a>) lists participant info with links to organizations, persons, and archive data.

"payment_methods": '8' (<a href="#payment">Payment</a>) details payment methods via id and name.

"persons": '1228' (<a href="#participants">Participants</a>) contains person data with id, name, address, and contact information.

"preferences": '46' (<a href="#participants">Participants</a>) stores user preferences linked to users, participants, and subscriptions.


## <a name="q">Q:2</a> <a href="#top">&uarr;</a>


"questionnaire_messages": '1872' (<a href="#questionnaire">Questionnaire</a>) holds event type, aggregate root ID, payload.
"questionnaire_snapshot": '992' (<a href="#questionnaire">Questionnaire</a>) stores questionnaire data, linked to users, with completion status, etc.


## <a name="r">R:5</a> <a href="#top">&uarr;</a>


"registered_dealer_jurisdictions": '323' (<a href="#participants">Participants</a>) links participant ID to state ID.

"regulators": '13' (<a href="#offerings">Offerings</a>) holds regulator info, incl. id, state, address, and postal code.

"representative_role": '16' (<a href="#Issuers">Issuers</a>) stores information about representative roles, incl. id, name, description, and more.

"representative_roles": '1452' (<a href="#Issuers">Issuers</a>) links representatives to roles, with representative ID and role ID.

"representatives": '970' (<a href="#issuers">Issuers</a>) Lists representative data, incl. id, person_id, title, organization, and more.


## <a name="s">S:10</a> <a href="#top">&uarr;</a>


"share_classes": '2' (<a href="#offerings">Offerings</a>) Stores share class info, incl. ID, name, and code.

"states": '64' (<a href="#participants">Participants</a>) Store state information with fields for ID, name, abbreviation, country (USA or CAN), type (state, commonwealth, territory, province), and full name.

"subscriber_questionnaire": '862' (<a href="#questionnaire">Questionnaire</a>) Store subscriber questionnaire information with fields for subscription ID, ownership of securities, insider information, and investment advice.

"subscriber_security_owners": '4' (<a href="#questionnaire">Questionnaire</a>) Store subscriber security ownership information with fields for security owner ID, name, address, and country.

"subscription_exemption_data": '919' (<a href="#subscriptions">Subscriptions</a>) Holds data for each subscription, linked to subscriptions table.

"subscription_international_eligibility": '27' (<a href="#subscriptions">Subscriptions</a>) holds international eligibility data, linked to subscriptions.

"subscription_payments": '145' (<a href="#payment">Payment</a>) stores payment data, with composite primary key, linked to subscriptions, transactions, payment methods.

"subscription_us_ai_choices": '47' (<a href="#Subscriptions">Subscriptions</a>) holds AI choice data, linked to subscriptions and subscriber questionnaire.

"subscription_us_eligibility": '530' (<a href="#Subscriptions">Subscriptions</a>) holds US eligibility info, incl. rep, own account, and investment direction.

"subscriptions": '1031' (<a href="#subscriptions">Subscriptions</a>) contains subscription data, incl. participant, representative, request, date, and agreement info.


## <a name="t">T:6</a> <a href="#top">&uarr;</a>


"task_finance_types": '48471' (<a href="#closingtasks">Closing Tasks</a>) Links tasks and finance_types, with task_id and finance_type_id as composite primary key.

"tasks": '10486' (<a href="#closingtasks">Closing Tasks</a>) Contains information on tasks with fields such as id, title, type, parent_task_id, and offering_id. Multiple foreign keys to other tables.

"tests": '6' (<a href="#documents">Documents</a>) Stores test information with columns for id, template, offering_id, subscription_id, reference_output, test_output, status, created_at, updated_at, and executed_at.

"trade_out_questions": '190' (<a href="#offerings">Offerings</a>) Stores offering trade-out information with columns for offering_id, is_trade_out, and jurisdictions.

"transactions": '178' (<a href="#payment">Payment</a>) Stores transaction information with columns for id, status, created_at, updated_at, amount, type, and failure_reason.

"twig_context": '943' (<a href="#documents">Documents</a>) Stores context of Twig template execution with columns for subscription_id, var_name, and var_value.


## <a name="u">U:2</a> <a href="#top">&uarr;</a>


"users": '271' (<a href="#participants">Participants</a>) Stores user information such as unique identifier, login credentials, profile information, activity, last login, and reference to persons table.

"users_groups": '281' (<a href="#participants">Participants</a>) Stores information on user groups and user-group relationships.


## <a name="w">W:2</a> <a href="#top">&uarr;</a>


"warrant_acceleration_settings": '189' (<a href="#offerings">Offerings</a>) Contains information on warrant acceleration with fields for offering identifier, acceleration status, trigger criteria, price options, notice period, and expiration period, with foreign key to offerings table.

"warrant_certificates": '0' (<a href="#offerings">Offerings</a>) Contains certificate_id and expiry_date, with certificate_id as primary key and foreign key to certificates table.




## <a name="participants">Participants: 11</a> <a href="#top">&uarr;</a>

"participants": '775' (<a href="#participants">Participants</a>) lists participant info with links to organizations, persons, and archive data.

"persons": '1228' (<a href="#participants">Participants</a>) contains person data with id, name, address, and contact information.\
"contact_info": '1957' (<a href="#participants">Participants</a>) Holds contact info for persons/organizations/representatives w/city, address, phone, email, website, and social media links.\
"registered_dealer_jurisdictions": '323' (<a href="#participants">Participants</a>) links participant ID to state ID.\
"states": '64' (<a href="#participants">Participants</a>) Store state information with fields for ID, name, abbreviation, country (USA or CAN), type (state, commonwealth, territory, province), and full name.\
"country": '249' (<a href="#participants">Participants</a>) Contains country info w/code and name.

"users": '271' (<a href="#participants">Participants</a>) Stores user information such as unique identifier, login credentials, profile information, activity, last login, and reference to persons table.\
"users_groups": '281' (<a href="#participants">Participants</a>) Stores information on user groups and user-group relationships.\
"groups": '2' (<a href="#questionnaire">Questionnaire</a>) stores group information.

"preferences": '46' (<a href="#participants">Participants</a>) stores user preferences linked to users, participants, and subscriptions.

## <a name="issuers">Issuers: 13</a> <a href="#top">&uarr;</a>

"organizations": '317' (<a href="#issuers">Issuers</a>) stores information on organizations, with legal name, short name, etc.\
"corporate_details": '48' (<a href="#issuers">Issuers</a>) Contains org's corporate details w/info about shareholders agreements and private issuers.\
"naics": '61' (<a href="#Issuers">Issuers</a>) has NAICS code and title information.\
"business_corporations_acts": '15' (<a href="#issuers">Issuers</a>) Contains info about businesses/corporations w/id and name columns.\
"number_of_employees": '4' (<a href="#Issuers">Issuers</a>) has employee count information.

"default_offering_settings": '10' (<a href="#offerings">Offerings</a>) Contains default offering settings for orgs w/tax credits, direct payments, and interac payments info.

"organization_jurisdictions": '449' (<a href="#issuers">Issuers</a>) maps organizations to states.\
"organization_exchanges": '129' (<a href="#issuers">Issuers</a>) links organizations and exchanges, with exchange information.\
"organization_share_classes": '148' (<a href="#issuers">Issuers</a>) has information on organization share classes with foreign keys to organizations and share_classes tables.


"representatives": '970' (<a href="#issuers">Issuers</a>) Lists representative data, incl. id, person_id, title, organization, and more.\
"representative_role": '16' (<a href="#Issuers">Issuers</a>) stores information about representative roles, incl. id, name, description, and more.\
"representative_roles": '1452' (<a href="#Issuers">Issuers</a>) links representatives to roles, with representative ID and role ID.

"Issuer_withdrawals": '14' (<a href="#Issuers">Issuers</a>) tracks issuer withdrawals with multiple foreign keys to participants, transactions, and subscriptions tables.\
"Issuer_vopay_accounts": '0' (<a href="#Issuers">Issuers</a>)  stores issuer Vopay account details, with a foreign key to participants table.\
"issuer_vopay_account_info": '0' (<a href="#Issuers">Issuers</a>)  has issuer Vopay account information.

## <a name="offerings">Offerings: 20</a> <a href="#top">&uarr;</a>

"offering": '243' (<a href="#offerings">Offerings</a>) stores information about offerings.\
"offering_settings": '164' (<a href="#offerings">Offerings</a>) has information on offering settings.

"offering_convertible_settings": '4' (<a href="#offerings">Offerings</a>) stores convertible setting information for offerings.

"offering_jurisdictions": '2380' (<a href="#offerings">Offerings</a>) maps offerings to jurisdictions.\
"regulators": '13' (<a href="#offerings">Offerings</a>) holds regulator info, incl. id, state, address, and postal code.

"offering_exemptions": '904' (<a href="#offerings">Offerings</a>) maps offerings to exemptions.\
"exemptions": '11' (<a href="#offerings">Offerings</a>) Defines exemptions for offerings.

"offering_proceeds_expenses": '76' (<a href="#offerings">Offerings</a>) stores information on offering proceeds and expenses.\
"share_classes": '2' (<a href="#offerings">Offerings</a>) Stores share class info, incl. ID, name, and code.

"trade_out_questions": '190' (<a href="#offerings">Offerings</a>) Stores offering trade-out information with columns for offering_id, is_trade_out, and jurisdictions.\
"exchange_tiers": '3' (<a href="#offerings">Offerings</a>) Defines exchange tiers w/name field.\
"exchanges": '3' (<a href="#offerings">Offerings</a>) Defines exchanges w/name and short_name fields.

"offering_payment_options": '234' (<a href="#offerings">Offerings</a>) has information on offering payment options.

"offering_closings": '42' (<a href="#offerings">Offerings</a>) has information on offering closings.

"certificate_instructions": '369' (<a href="#offerings">Offerings</a>) Stores certificate info w/ID, name, middle names, entity type, and additional data, along w/contact info foreign key.\
"certificates": '0' (<a href="#offerings">Offerings</a>) Contains certificate info w/ID, name, creation time, and additional data.

"warrant_acceleration_settings": '189' (<a href="#offerings">Offerings</a>) Contains information on warrant acceleration with fields for offering identifier, acceleration status, trigger criteria, price options, notice period, and expiration period, with foreign key to offerings table.\
"warrant_certificates": '0' (<a href="#offerings">Offerings</a>) Contains certificate_id and expiry_date, with certificate_id as primary key and foreign key to certificates table.

"offering_bank_info": '5' (<a href="#offerings">Offerings</a>) has bank offering information.

"offering_tokens": '654' (<a href="#offerings">Offerings</a>) stores information on offering tokens.


## <a name="subscriptions">Subscriptions: 6</a> <a href="#top">&uarr;</a>

"subscriptions": '1031' (<a href="#subscriptions">Subscriptions</a>) contains subscription data, incl. participant, representative, request, date, and agreement info.

"subscription_exemption_data": '919' (<a href="#subscriptions">Subscriptions</a>) Holds data for each subscription, linked to subscriptions table.

"subscription_us_eligibility": '530' (<a href="#Subscriptions">Subscriptions</a>) holds US eligibility info, incl. rep, own account, and investment direction.\
"subscription_us_ai_choices": '47' (<a href="#Subscriptions">Subscriptions</a>) holds AI choice data, linked to subscriptions and subscriber questionnaire.

"disclosed_principals": '28' (<a href="#Subscriptions">Subscriptions</a>)  Holds disclosed principals info in subscriptions w/subscription, participant, and representative data.\
"subscription_international_eligibility": '27' (<a href="#subscriptions">Subscriptions</a>) holds international eligibility data, linked to subscriptions.

### <a name="questionnaire">Questionnaire: 5</a> <a href="#top">&uarr;</a>

"subscriber_questionnaire": '862' (<a href="#questionnaire">Questionnaire</a>) Store subscriber questionnaire information with fields for subscription ID, ownership of securities, insider information, and investment advice.\
"questionnaire_messages": '1872' (<a href="#questionnaire">Questionnaire</a>) holds event type, aggregate root ID, payload.\
"questionnaire_snapshot": '992' (<a href="#questionnaire">Questionnaire</a>) stores questionnaire data, linked to users, with completion status, etc.

"accredited_investor_choices": '25' (<a href="#questionnaire">Questionnaire</a>) Contains info on accredited investor choices w/name, description, & flag indicating usage by individual/non-individual subscribers.\
subscriber_security_owners": '4' (<a href="#questionnaire">Questionnaire</a>) Store subscriber security ownership information with fields for security owner ID, name, address, and country.


### <a name="documents">Documents: 7</a> <a href="#top">&uarr;</a>

"documents": '1161' (<a href="#documents">Documents</a>) Stores document info w/id, creation date, uploaded status, file name, creator ID, task ID, subscription ID, agreement template ID, offering ID, and participant ID.\
"document_templates": '25379' (<a href="#documents">Documents</a>) Stores document templates w/id, title, body, last modified date/time, and generated body.\
"twig_context": '943' (<a href="#documents">Documents</a>) Stores context of Twig template execution with columns for subscription_id, var_name, and var_value.

"agreement_templates": '469' (<a href="#documents">Documents</a>) Stores agreement templates for finders, subscribers, risk acknowledgment, and exercise warrants w/type, ID, default status, usage time, and master ID.

"envelope_document": '480' (<a href="#Documents">Documents</a>) Associates documents with envelopes w/envelope_doc_id and envelope_doc_type attributes.\
"docusign_envelope": '467' (<a href="#documents">Documents</a>) Stores docusign envelope info w/ID, GUID, status, and type (subscription, finder, task).\
"tests": '6' (<a href="#documents">Documents</a>) Stores test information with columns for id, template, offering_id, subscription_id, reference_output, test_output, status, created_at, updated_at, and executed_at.

### <a name="payment">Payment: 6</a> <a href="#top">&uarr;</a>

"payment_methods": '8' (<a href="#payment">Payment</a>) details payment methods via id and name.\
"subscription_payments": '145' (<a href="#payment">Payment</a>) stores payment data, with composite primary key, linked to subscriptions, transactions, payment methods.\
"transactions": '178' (<a href="#payment">Payment</a>) Stores transaction information with columns for id, status, created_at, updated_at, amount, type, and failure_reason.\
"funding_withdrawal_log": '248' (<a href="#payment">Payment</a>) logs funding and withdrawal transactions.

"bernard_messages":'59' (<a href="#payment">Payment</a>) Stores messages sent via system w/columns for message ID, queue, message, visibility, and sent time.\
"bernard_queues": '0' (<a href="#payment">Payment</a>) Lists all available queues in system w/column for queue name.

### <a name="closingtasks">Closing Tasks: 3</a> <a href="#top">&uarr;</a>

"tasks": '10486' (<a href="#closingtasks">Closing Tasks</a>) Contains information on tasks with fields such as id, title, type, parent_task_id, and offering_id. Multiple foreign keys to other tables.\
"task_finance_types": '48471' (<a href="#closingtasks">Closing Tasks</a>) Links tasks and finance_types, with task_id and finance_type_id as composite primary key.\
"finance_types": '8' (<a href="#closingtasks">Closing Tasks</a>) table stores finance type information with name, offering type, and exchange_id fields.


## <a name="finders">Finders: 7</a> <a href="#top">&uarr;</a>

"offering_finders": '159' (<a href="#Finders">Finders</a>) maps offerings to finders.\
"finder_eligibility": '120' (<a href="#finders">Finders</a>) holds eligibility data for participants in offerings with fields for offering_id, participant_id, is_facilitated, and more.\
"finder_issuer_relationship": '85' (<a href="#finders">Finders</a>) stores information on the relationship between finders and issuers in offerings. It includes fields for finder_id, issuer_id, and relationship type.\
"finder_relationship_options": '24' (<a href="#finders">Finders</a>)  has options for finder-issuer relationships.\
"finder_relationship_options_exchanges": '44' (<a href="#finders">Finders</a>) maps finder relationship options to exchanges.\
"finder_status": '0' (<a href="#finders">Finders</a>) stores finder statuses.\
"finders_compensation_data": '1144' (<a href="#finders">Finders</a>) has information on finders compensation.

## <a name="system">System: 5</a> <a href="#top">&uarr;</a>

"app_config": '3' (<a href="#system">System</a>) Holds configuration info for the app.\
"audit_logs": '280272' (<a href="#system">System</a>) Stores audit log info with columns for log time, user, action, and affected records.\
"ci_sessions": '453' (<a href="#system">System</a>) Stores user session info w/ID, session data, last activity, and IP address.\
"login_attempts": '0' (<a href="#System">System</a>)  has login attempts with IP, login, and time fields.\
"migrations": '0' (<a href="#System">System</a>) tracks version information.