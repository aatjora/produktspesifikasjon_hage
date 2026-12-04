### Datamodell

**Kilde:** [JSON Schema](inputs/hager/egen-datamodell.feature_types.json)





<a href="egen-datamodell_feature_catalogue.png" title="Klikk for stor visning"><img src="egen-datamodell_feature_catalogue.png" alt="Datamodell Egen datamodell" style="max-width: 100%; height: auto;" /></a>

#### TreBusk

Trær og Busker

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>posisjon</td>
      <td>Posisjonen til tre eller busk, målt der stamme går ned i bakke.</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde fra bakke til toppen av tre eller busk, målt i meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>art</td>
      <td>Artsbetegnelse på norsk</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>variant</td>
      <td>Variant av art, eks "Maiden's blush", "Åkerø"</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>art<wbr />Vitenskapelig</td>
      <td>Vitenskapelig artsbetegnelse (latin)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Egennavn på treet eller busken (eks. "Jungelen", "Tuntreet", "Sommerepletreet", "Eddie").</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>blomstring</td>
      <td>Omtrentlig dato når det er vanlig at treet eller busken blomstrer.  Dersom blomstringstiden er lang, kan flere datoer benyttes.</td>
      <td>Date</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>høsting</td>
      <td>Omtrentlig dato når det er vanlig at frukt eller bær fra treet eller busken kan høstes.  Dersom høstingstiden er lang, kan flere datoer benyttes.</td>
      <td>Date</td>
      <td>0..*</td>
    </tr>
  </tbody>
</table>
