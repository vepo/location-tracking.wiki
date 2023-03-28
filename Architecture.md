This should be an Event Sourcing System. A REST API ingests the data and we can have some systems that use other communication mechanisms, but they should talk using Apache Kafka between all systems.


```yaml
asyncapi: 2.6.0
info:
  title: Location Tracking
  version: 0.1.0
  license:
    name: Apache 2.0
    url: https://www.apache.org/licenses/LICENSE-2.0
channels:
  positions:
    subscribe:
      message:
        $ref: '#/components/messages/positions'
components:
  messages:
    positions:
      name: positions
      title: Position of an object information
      summary: Position of an object information
      contentType: application/json
      payload:
        $ref: "#/components/schemas/positionsPayload"
  schemas:
    positionsPayload:
      type: object
      properties:
        ownerId:
          type: string
        GeoLocation:
          $ref: "#/components/schemas/geoLocation"
    geoLocation:
      type: object
      properties:
        lat:
          type: number
        lon:
          type: number
```

