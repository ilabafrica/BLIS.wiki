### Instrumentation UI
This can be accessed from the `Lab Configuration > Equipment`

#### View a listing of all configured equipment

![List Equipment](https://github.com/ilabafrica/iBLIS/blob/6585a0cf3f9b21e61c482f496390ff3e340d4fb1/public/i/list-equipment.png)

#### View the details of any of the listed equipment

![View Equipment Details](https://github.com/ilabafrica/iBLIS/blob/6585a0cf3f9b21e61c482f496390ff3e340d4fb1/public/i/equipment-details.png)

#### Edit the details of any of the listed equipment

![Edit Equipment](https://github.com/ilabafrica/iBLIS/blob/6585a0cf3f9b21e61c482f496390ff3e340d4fb1/public/i/edit-equipment.png)

- The `Select Test Types` section lists all the tests configured on the system.
- The checkbox alongside each test shows which ones the given equipment can perform.
- The textbox alongside each test holds a the name of the class that tells BLIS how to fetch the data from the equipment. This class must have been created and included in an appropriate location on the system e.g. `/app/kblis/instrumentation/`.

#### Add new equipment

![Add New Equipment](https://github.com/ilabafrica/iBLIS/blob/6585a0cf3f9b21e61c482f496390ff3e340d4fb1/public/i/new-equipment.png)

#### Delete existing equipment

- Click the **DELETE** button on the equipment index page


### Implementation
BLIS interfaces with the connected equipment courtesy of a class file that extends the `AbstractInstrumentor` class which in turn implements the `InstrumentorInterface`. A sample file is provided (*CeltacWBC.php*) showing the format in which BLIS expects the result of the `getResult()` method.