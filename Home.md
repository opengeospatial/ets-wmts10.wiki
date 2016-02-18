# WMTS 1.0 Conformance Test Suite

The selection and execution of tests is rather tortuous. A test run starts off in `WMTS_ETS.xml` with the following steps:

1. Fetch service metadata 
  - **Note**: XML Schema validation is _disabled_ by default; Schematron is not used at all to perform rule-based validation (to check constraints that are beyond an XML Schema grammar)
2. call-function "wmtsBootstrap:bootstrap.restful" (check advertised capabilities)
3. call-function "wmts:testMenus" (select tests)
4. call-function "wmtsFunctions:invokeTestGroupsForBinding" (run selected tests)

There is a [draft ATS](http://opengeospatial.github.io/ets-wmts10/ats.html) that offers some guidance regarding test coverage.

There are several test groups defined for each binding.

<table border="1">
  <tr>
    <th>Binding</th>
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
</table>
