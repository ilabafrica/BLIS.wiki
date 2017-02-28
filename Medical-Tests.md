### Introduction
Different medical systems have distinct stages and processes of conducting medical test. This document will track the life cycle of a medical test on-board iBLIS.

After receiving test request from a patient or other embedded systems the immediate step is to book for the test via the laboratory system. The initial stage of capturing the test details is most important stage.  In essence, accurate data capturing will streamline the logical steps to ensure that what you test is what you meant to test, and that the final test report meets the client’s needs and expectations.

### Ordering for a Test
For a test order to be initiated the patient must be registered in the system via the patient interface. This will provide the patient details which in-turn will be used for ordering the test. Test order can also be requested from an external system.

### Test Booking UI
Below is the first interface during the testing process. There several search fields on UI. The first one allow you to filter the test based on the test type, the second one will allow you to filter using test status and third one will use date as the filtering criteria. It includes the already ordered tests, tests status and a ![New test button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2010.PNG) button for initializing new test order
![Booking a Test](https://github.com/ilabafrica/iBLIS/blob/gh-pages/public/i/TestKblis%201.PNG)

### New Test order
The iBLIS system can accept and initiate test requests through different approaches.
######i). By use of the Tests Link
The step below shows how ordering a test from the default tests page can be achieved. 

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Click the `New Test` button to launch the test order.
3. Select the desired patient by tying the patient `Id or Name` or by clicking the `GO` button to list the available patients.![patient selection](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2011.PNG)
4. In the New test page, input the `visit type`, the requesting `physician` and from the listed tests, select the desired test(s).![Ordering New Test](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/Newtest%20kblis%203.PNG)
5. Click the save button. 

######ii). By use of the patient's details page
A test can be booked directly from the patient details page.This page can be accessed after selecting the patient at subject of the tests. 

1. Click on the `Patients` link on the side bar navigation menu on the left of the screen.

1. Identify the desired patient and click the corresponding View button to load the Patient Details page.
![Using patient page to invoke a test](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/TestpatientKblis%205.PNG)

1. On the Patient Details page, click the `New Test` button.

######iii). By use of an external system
A test can also be booked via an external system. iBLIS will have a module through which a test order can be invoked by multiple external systems. This will only happen if the systems can integrate and map fully with iBLIS. External system configuration and integration with iBLIS will depend on the available systems in any given hospital. All the embedded systems will fully be tested to ensure a smooth running of iBLIS and the particular system at stake before inter-dependability can be authorized.

### Test Details
This UI is used for viewing the details of a test and making any changes which might have been captured wrongly during the test process.It is also shows the all the changes made right from the time a new test is ordered till the test results are verified. These processes accompanying these changes include; Test Status, Accept or reject test, accept or reject a specimen, start a test, entering results, rejecting results and test verification.

 1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
 2. Select the test you want to view.
 3. Click on the ![view button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2018.PNG) button to proceed to test details page.

![Test details](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/Test%20details%20kblis%204.PNG)

### Specimen Change
Once a test has been created the next stage is to collect specimen. The specimen is  collected and verified. The type of the specimen sample can vary from one test to another. To change from one specimen type to another follow the steps below;

 1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
 2. Select the test of interest and check where Test Status is `specimen not collected`.
 3. Click on the ![change button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2022.PNG) button and choose the desired specimen type.![Change specimen](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2012.PNG)
 4. Click `Save`. 

### Specimen Acceptance
Before the testing process is started the acceptance of the specimen must be registered in the iBLIS system. This will be achieved through;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test of interest and check where Test Status is `specimen not collected`.
3. Click on the ![Accept button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2019.PNG) button to acknowledge the specimen.
4. This will change the specimen status to started and the button to `Start` the test will show.![Accepted](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2013.PNG)

### Specimen Rejection
Specimen can be rejected on several levels in iBLIS. The first level is during specimen collection. Mistakes can be made hence making the specimen invalid. On other occasions the specimen samples can be damaged or contaminated during testing.This too invalidates the specimen. Finally, the specimen can be rejected because the test results do not conform with what is expected.  If the collected specimen can not progress to testing and actualize the test due to various reasons it can then be rejected through;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test of interest and check where Test Status is `specimen accepted`.
3. Click on the ![Reject button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2017.PNG) button to disapprove the specimen.

![Rejecting a test page](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2014.PNG)

### Starting a Test
A test can only be started if the collected specimen is authentic. Once the specimen is verified and allowed to proceed to testing.The testing process can be given a green light to commence through;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test of interest and check where Test Status is `Specimen Accepted`.
3. Click on the ![Start button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2020.PNG) button to commence the testing process.

### Referring a Test
In some cases the hospital may not have the capability to actualize some of tests.This will result to the test being referred to another medical institution for testing. The accepted specimen can be referred via;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test of interest and check where Test Status is `Test Pending` and specimen is accepted.
3. Click on the ![Refer Sample button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2023.PNG) button.

![Refer sample](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/Refer%20sample%20kblis%207.PNG)

### Test Results Acceptance and Entering
After a succesful test, the results are then recorded into iBLIS. The page can be accessed via;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test that whose results are inn.
3. Click on the ![Enter results button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2016.PNG) button  to feed the results into the system.

![Entering results](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/Enter%20results%20kblis%208.PNG)

### Editing Test Results
If the test results were entered incorrectly they can be edited.This can only be done before test verification. Follow the steps below to edit test results;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test whose results are to be edited and test status is `completed`.
3. Click on the ![Edit results](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2021.PNG) button  to make the changes.

![Editing](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/Editing%20kblis%209.PNG)

### Test Verification

A test can only be verified if all the above processes and conditions are correctly actualized. The verification will be done by an experienced medical personnel.The results will be compared against preset criteria designed for verifying the particular test.
Once the test is verified, is can be given `verified indicator` on the system by;

1. Click on the `Tests` link on the side bar navigation menu on the left of the screen.
2. Select the test whose results are to be verified and test status is `completed`.
3. Click on the `Verify` button to proceed to the test details page.
4. Click on the ![button](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2015.PNG) button on the test details page to commit the verification.
![verified](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/kblis%2014.PNG)