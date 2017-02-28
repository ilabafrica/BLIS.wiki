#### Conceptualization

- How do we dynamically add new functionality to handle new analyzers?
  Using a *plugin* facility.
- Can *kBLIS* fetch results from different analyzers of the same type? e.g. CELTAC1 in Ward 1 and CELTAC2 in Ward 2.

   **Yes!** That's why we have 2 buttons. 
  - ![New Driver](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/new-driver.png) is for adding the driver (common to all machines of the same type).

  - ![New Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/new-equipment.png) is for specifying the physical location of the machine.

#### Implementation

BLIS interfaces with the connected equipment courtesy of a class file that extends the `AbstractInstrumentor` class which in turn implements the `InstrumentorInterface`. A sample file is provided (*CeltacWBC.php*) showing the format in which BLIS expects the result of the `getResult()` method.

On importation, plugin files a copied to the `app/kblis/plugins/` directory. From there, they can be loaded into the application via [psr-4](http://stackoverflow.com/questions/22803419/why-use-a-psr-0-or-psr-4-autoload-in-composer-if-classmap-is-actually-faster).

#### Instrumentation UI
This can be accessed from the `Lab Configuration > Equipment` side menu.

1. **List Equipment**

   The default page shows a list of all Equipment already configured for use.

   ![List Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-list.png)

1. **View Equipment Details**

   Clicking the ![View](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/view.png) button displays the details of the listed equipment.

   ![View Equipment Details](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-details.png)

1. **Edit Equipment**

   The ![Edit](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/edit.png) button allows for changing the details of the listed equipment including:
   - name
   - description
   - ip address
   - host name

   ![Edit Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-edit.png)

   *The* `Supported Tests` *field depends on the equipment driver implementation thus is not editable.*

1. **Equipment Drivers**

   Driver files tell *kBLIS* how to access test information from analyzers. A driver implementation should publish following information:

   - the equipment name
   - a unique identification code
   - a description of the equipment
   - the medical tests it can perform. 

   To import a driver file,

   1. Click on the ![New Driver](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/new-driver.png) button on the `Equipment List` page.

   1. In the dialog box that appears, click the **Browse** button to open a files dialog box

      ![New Driver Dialog](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-new-driver-dialog.png)

   1. Select a driver file

      ![Import Plugin](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-import-plugin.png)

   1. Save the driver file

      ![Import Plugin 2](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-import-plugin-2.png)

   The new driver will now be listed as one of the available drivers.

   ![Equipment Add](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-add-2.png)

1. **Add New Equipment**

   In this step, the user defines the location of a particular machine by specifying the IP address and optionally the hostname to which the machine is attached. The process is initiated by clicking on ![New Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/new-equipment.png) from the `Equipment List` page.

   ![Add New Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-add.png)

   On saving, the new equipment is now listed as on of those available on the `Equipment List` page.

   ![List Equipment](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-list-2.png)

1. **Delete existing equipment**

   - Click the ![Delete](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/delete.png) button on the equipment index page

   - Click **Delete** in the resultant dialog box

     ![Equipment Delete](https://github.com/BaobabHealthTrust/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-delete.png)
