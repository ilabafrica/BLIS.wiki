#### Instrumentation UI
This can be accessed from the `Lab Configuration > Equipment` side menu.

1. **List Equipment**

The default page shows a list of all Equipment already configured for use.

![List Equipment](https://github.com/ilabafrica/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-list.png)

2. **View Equipment Details**

Clicking the 'View' button displays the details of the listed equipment.

![View Equipment Details](https://github.com/ilabafrica/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-details.png)

3. **Edit Equipment**

The "Edit" button allow for changing the details of the listed equipment including:
- name
- description
- ip address
- host name

![Edit Equipment](https://github.com/ilabafrica/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-edit.png)

4. **Add New Equipment**

![Add New Equipment](https://github.com/ilabafrica/iBLIS/blob/gh-pages/public/i/instrumentation/equipment-add.png)

5. **Delete existing equipment**

- Click the **DELETE** button on the equipment index page


#### Implementation
BLIS interfaces with the connected equipment courtesy of a class file that extends the `AbstractInstrumentor` class which in turn implements the `InstrumentorInterface`. A sample file is provided (*CeltacWBC.php*) showing the format in which BLIS expects the result of the `getResult()` method.