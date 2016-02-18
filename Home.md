# WMTS 1.0 Conformance Test Suite

The selection and execution of tests is rather tortuous. A test run starts off in `WMTS_ETS.xml` and then executes the following steps:

1. Fetch service metadata 
  - XML Schema validation is **disabled** by default. Schematron is not used at all to perform rule-based validation (to check constraints that are beyond an XML Schema grammar).
2. call-function "wmtsBootstrap:bootstrap.restful" (check advertised capabilities, e.g. for RESTful messaging)
3. call-function "wmts:testMenus" (select tests)
4. call-function "wmtsFunctions:invokeTestGroupsForBinding" (run test groups)
  - Tests are associated with test groups in `bootstrap.xml`.
5. call-function "wmtsFunctions:invokeSelectedTests" (in `wmtsFunctions.xml`)
6. call-test _$testName_ 
7. call-function _$functionName_ (in `wmtsFunctions.xml`; this file contains almost 30000 lines:exclamation:)


There is a [draft ATS](http://opengeospatial.github.io/ets-wmts10/ats.html) that offers some guidance regarding test coverage.

There are several test groups defined for each message encoding style described in the WMTS specification.

 <table>
  <tr>
    <th>Message encoding</th>
    <th>Test groups</th>
  </tr>
  <tr>
    <td>REST</td>
    <td>
    <ul>
      <li>CommonOperations.Mandatory.RESTful</li>
      <li>GetCapabilities.Mandatory.RESTful</li>
      <li>GetTile.Mandatory.RESTful</li>
      <li>GetTile.Implemented.RESTful</li>
      <li>GetFeatureInfo.Implemented.RESTful</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>KVP</td>
    <td>
    <ul>
      <li>TBD</li>
    </ul>
    </td>
  </tr>
  <tr>
    <td>SOAP</td>
    <td>
    <ul>
      <li>TBD</li>
    </ul>
    </td>
  </tr>
</table>

