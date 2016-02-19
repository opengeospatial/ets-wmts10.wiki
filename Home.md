# WMTS 1.0 Conformance Test Suite

The selection and execution of tests is rather tortuous. A test run starts off in `WMTS_ETS.xml` and then executes the following steps:

1. Fetch service metadata 
  - **Note**: XML Schema validation is _disabled_ by default. Schematron is not used at all to perform rule-based validation (to check constraints that are beyond an XML Schema grammar).
2. call-function "wmtsBootstrap:bootstrap.restful" (check advertised capabilities, e.g. for RESTful messaging)
3. call-function "wmts:testMenus" (select tests)
4. call-function "wmtsFunctions:invokeTestGroupsForBinding" (run test groups)
5. call-function "wmtsFunctions:invokeSelectedTests" (in `wmtsFunctions.xml`)
6. call-test _$testName_ 
7. call-function _$functionName_ (in `wmtsFunctions.xml`; this file contains almost 30000 lines:exclamation:)


There is a [draft ATS](http://opengeospatial.github.io/ets-wmts10/ats.html) that offers some guidance regarding test coverage.

There are several test groups defined for each message encoding style described in the WMTS specification. Tests are associated with a test group in the `bootstrap.xml` file (see following table)

 <table>
  <tr>
    <th>Message encoding</th>
    <th>Test groups</th>
  </tr>
  <tr>
    <td>REST</td>
    <td>
    <ul>
      <li>CommonOperations.Mandatory.RESTful
        <ul>
        <li>Server.RESTful.HTTP.Mandatory</li>
        <li>Server.RESTful.InvalidQueryString</li>
        </ul>
      </li>
      <li>GetCapabilities.Mandatory.RESTful
        <ul>
        <li>Server.RESTful.GetCapabilities.Request.Mandatory</li>
        </ul>
      </li>
      <li>GetTile.Mandatory.RESTful
        <ul>
        <li>Server.RESTful.GetTile.Mandatory</li>
        <li>Server.RESTful.GetTile.Missing</li>
        <li>Server.RESTful.GetTile.Invalid.Layer</li>
        <li>Server.RESTful.GetTile.Invalid.TileMatrixSet</li>
        <li>Server.RESTful.GetTile.Invalid.TileMatrix</li>
        <li>Server.RESTful.GetTile.Invalid.Tile.Row.No.TileMatrixSetLimits</li>
        <li>Server.RESTful.GetTile.Invalid.Tile.Col.No.TileMatrixSetLimits</li>
        <li>Server.RESTful.GetTile.Invalid.Tile.Style</li>
        <li>Server.RESTful.GetTile.Valid.Tile.Format</li>
        <li>Server.RESTful.GetTile.Valid.Tile.Size</li>
        </ul>
      </li>
      <li>GetTile.Implemented.RESTful
        <ul>
        <li>Server.RESTful.GetTile.Optional</li>
        <li>Server.RESTful.GetTile.Invalid.Tile.Row.TileMatrixSetLimits</li>
        <li>Server.RESTful.GetTile.Invalid.Tile.Col.TileMatrixSetLimits</li>
        <li>Server.RESTful.GetTile.Missing.Optional</li>
        <li>Server.RESTful.GetTile.Invalid.SampleDimension.Value</li>
        <li>Server.RESTful.GetTile.Default.SampleDimension</li>
        <li>Server.RESTful.GetTile.Current.SampleDimension</li>
        <li>Server.RESTful.GetTile.Valid.Tile.Transparency</li>
        </ul>
      </li>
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

