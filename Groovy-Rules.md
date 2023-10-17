### Example: Group Control
This example demonstrates how you can control multiple lights simultaneously. We will use a generic `Thing Asset` for demonstration purposes but you can replace it with your own asset.

1. Create assets:
   * Go to the `Assets` page and click the `+` 
   * Select the `Thing Asset` and name it **Lights controller**
   * Click `ADD` to create the asset
   * Create 2 additional assets named **Light 1** and **Light 2** by repeating the above steps.

2. Create on/off attribute:
   * Select the **Lights controller** asset and click on `MODIFY`
   * Click on `+ ADD ATTRIBUTE`
   * Create an attribute with type `Custom attribute`, Name `onOff` and Value type `Boolean` and click `ADD`
   * Click on the `>` of the newly created `onOff` attribute and click on `+ ADD CONFIGURATION ITEMS`
   * Select `Rule state` and click `ADD`
   * Click on `SAVE` to save the changes
   * Repeat the above steps for **Light 1** and **Light 2**

3. Create a group:
   * Select **Light 1** and **Light 2** in the list of assets and drag them under Light controller

4. Create the group rule:
   * Select the Lights controller asset and note down the asset ID somewhere (the last part of the URL)
   * Go to the `Rules` page and click the `+`
   * Select `Groovy`, a basic groovy rule example appears in the code editor. Remove this example
   * Copy the [Group Control Groovy Rule](https://github.com/openremote/openremote/blob/master/test/src/test/resources/org/openremote/test/rules/ChildAssetControl.groovy) into the code editor field
   * In the code editor, replace the `parentAssetId` with the asset ID of your **Lights controller** asset
   * Name the rule **Lights controller rule** and click on `SAVE`

After you have followed the above steps you should be able to control **Light 1** and **Light 2** by clicking on the `On off` button of the **Lights controller**. You are still able to control lights individually but its value is overwritten each time the **Lights controller** is used. You can use this rule as a starting point for your own custom group rules.
