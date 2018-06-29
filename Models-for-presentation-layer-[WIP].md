```
RacePreview {
    id
    name
}

Race {
    id
    name
    season
    round
    circuit
    date
    time
    results : RaceResults
    qualy results : QualyResults
}


The value of the position attribute in the Result element is always an integer, giving the finishing order of all drivers. The value of the positionText attribute is either an integer (finishing position), “R” (retired), “D” (disqualified), “E” (excluded), “W” (withdrawn), “F” (failed to qualify) or “N” (not classified). Further information is given by the status element. A grid position value of ‘0’ indicates the driver started from the pit lane.
RaceResults {
    driverId
    constructorId
    points
    positionText
    startPosition
    finishPosition?
    fastestLap : FastestLap
    laps
    time : Time
}

```