In order to speed up creating tests for our classes, we can create a template in Resharper. This template will appear when you do the `Alt+Insert` shortcut key.

1. First, let’s open up the ReSharper | Tools | Templates Explorer…
2. In templates explorer, click the `New Template` icon
3. Enter description in text box to name our template.
4. Copy paste code below:

`using System;`
`using Microsoft.VisualStudio.TestTools.UnitTesting;`

`namespace $NAMESPACE$`
`{`
    `[TestClass]`
    `public class $CLASS$`
    `{`
        `private static TestContext _testContext;`

        `[ClassInitialize]`
        `public static void SetupTests(TestContext testContext)`
        `{`
            `_testContext = testContext;`
        `}`
		
		`[TestMethod]`
		`public void Test1()`
        `{`
		
		`}`
	`}`
`}`

5. Edit the parameters for the following:
   `$NAMESPACE$` - select `Default namespace for current file`
   `$CLASS$` - select `Current file name without extension`