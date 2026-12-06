What happens when you open a news website?
Research data for The Transactional Nexus of Economic Value: Towards a General Theory of Services Supplied for Consideration in EU VAT
Paweł Marcin Dudek · Jagiellonian University, Kraków, paweldudek@gmail.com

A reader opens a news article to read it. During the same visit, scripts on the page may read properties of the reader’s device, and the browser may send information about the visit to businesses involved in selling advertising space. This study examined what the browser actually read or sent, which recipients were visible, and what happened when the reader had not clicked a consent button or had expressly rejected consent.

The study informs a question of EU VAT law. Accounts of online services supplied without monetary payment often ask whether readers give data in return for access. The article asks a different question: where a business produces information by observing how a reader consumes its service, can undergoing that measurement constitute the reader’s consideration? The browser records document the conduct on which the legal argument rests. They do not, by themselves, establish that a taxable transaction took place.
Study design
The sample comprised 81 national news, public-service and sports websites, three from each EU Member State. Sites were selected from the July 2026 Semrush national traffic rankings under the article’s media eligibility criteria. Three originally selected sites were replaced for technical reasons. The final list, including the substitutions, is in final_active_sample_81.csv.

In late August and September 2026, a Python program run through PowerShell opened the sites in Chrome on Windows from Kraków, Poland. Visits started in separate browser sessions without cookies carried over from earlier visits. The table distinguishes the main observations from the supplementary studies; the rows do not represent additional groups of websites.
Part of the study	Websites	What was recorded
Advertising requests and recipients	81	Two visits per site: information included in bid requests, the domains receiving them and any declared selling chain visible in the request.
Consent and transmission	43 + 38	On 43 sites, acceptance and rejection were each tested twice. Both choices were verified in both repetitions on 30 sites. The other 38 sites in the original sample were visited twice without taking any action on consent.
Device and browser properties	80	One completed supplementary visit per site recorded which properties scripts accessed and which functions they called.
Roles in advertising auctions	29	Two visits per site examined which auction functions were visible in the browser. The audit covered all 23 sites with an observed supply-chain declaration and six sites with other technical configurations.


Findings and source files
1. What did scripts read? In the supplementary study, scripts read the browser’s user-agent string on 72 of 80 sites, screen width and height on 66, the time-zone offset on 63, reported device memory on 48 and the number of logical processors on 36. On four sites, the recorded function names explicitly referred to fingerprinting, for example collectFingerprint or getCanvasFingerprint. These observations show what the scripts did. They do not establish that the same device was successfully recognised on a later visit.
Source: device_api_events.csv and device_run_summary.csv in results_fingerprint_gap_r2_reports_80of81.zip

2. Who received advertising requests? A bid request invites a bid for an opportunity to display an advertisement. On 29 of the 81 sites, at least one external domain received a bid request containing a field covered by the study on both visits. Among those 29 sites, the median was five recurring recipient domains per site; the highest count was twelve, on tvnet.lv. These are counts of domains, not companies.
Source: openrtb_targeting_signal_observations.csv.

3. Who participated in selling the advertising space? On 23 of the 81 sites, bid requests included a SupplyChain Object (schain): a declaration listing advertising systems and seller accounts involved in offering that impression. The arrangements included publishers’ own systems, companies in the publisher’s group and outside intermediaries. Several systems could appear on the same site, and the same seller could appear in more than one system. The separate 29-site audit examined what these participants could be seen doing.
Sources: results_final_supply_reports.zip; DEEMED_SUPPLIER_FUNCTIONAL_29_REVIEW_20260910_180540.zip.

4. What continued after rejection? On the same 30 sites with verified choices, bid requests were observed in both repeat visits on 16 sites after acceptance and 10 after rejection. Of those 16 and 10 sites, respectively, 14 and 7 sent bid requests containing a non-empty user-identifier field. On two further sites, identifier fields were sent after rejection outside bid requests. A separate count found that on 17 of the 30 sites, the same device or browser field was sent to the same external domain in both visits after rejection. These groups overlap.

On all 30 sites, the consent record showed no affirmative consent under the Transparency & Consent Framework after rejection. On 12, the record separately indicated legitimate interest for purposes including ad selection and measurement. This describes what the site recorded; it does not establish the legal basis of an individual transmission.
Sources: PHASE_AWARE_43_EVIDENCE_REVIEW_20260908_211450.zip; CONSENT_SCOPE_REVIEW_20260927_162712.zip.

5. What happened before any choice? Bid requests were observed in both repetitions on 9 of 81 sites before a consent action or during a visit in which no action was taken. This comprised six of the 43 sites observed before a choice and three of the 38 visited without interacting with the banner. On 3 of those 9 sites, the request also contained a non-empty user-identifier field. A visit without a choice is distinct from a visit after a verified rejection.
Sources: PHASE_AWARE_43_EVIDENCE_REVIEW_20260908_211450.zip; PASSIVE_NO_ACTION_38_REVIEW_20260909_111443.zip.

6. One intermediary in detail: WPartner. Across 18 visits to nine sites in nine EU countries, the browser sent 95 bid requests to ssp.wp.pl/bidder/. The public WPartner programme terms provide a different kind of evidence: they describe how GO.PL conducts auctions and supplies the report on which its contractual partner, called the Publisher, bases its invoice to GO.PL. The browser records establish where the requests went. They do not establish that GO.PL contracted with or paid the website owner directly in each of the nine cases. 
Source: bidder_request_structure.csv in WP_SSP_DOCUMENTARY_AUDIT_REVIEW_20260910_190345.zip. The programme terms are available at https://wpartner-2025.wpcdn.pl/

7. Measurement outside the platforms’ own services. On publishers’ websites, the browser also sent requests to Meta and Google domains with parameters characteristic of Meta Pixel and Google Analytics. This documents the presence of those measurement tools beyond the operators’ own services. It does not show whether a particular visit was later used to select an advertisement on Facebook, Google Search or YouTube.
Source: network_parameter_name_inventory.csv.
Scope of the evidence
All visits were automated; no human readers were recruited or observed. A local read, an outgoing request and subsequent use by its recipient are three different events. The study could observe the first two. It could not inspect processing on recipients’ servers, reconstruct every contractual relationship or determine how the revenue from a particular impression was divided.

The empirical footnotes in the article identify the records and counting rules behind individual findings. The repository provides data rather than a complete release of the collection software.
