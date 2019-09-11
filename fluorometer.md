### After a redeployment
 * Update [fluorometer_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/fluorometer_config.csv)
 * Then power cycle the device.

### Data problems...
 * If the [python receiver](http://fluorometer.gconode01.dm.marine.ie/) cannot be reached...
    * gconode01 might not be running?
    * is the fluorometer collector showing ok in supervisord?
    * there might be a problem with supervisord on gconode01?
    * there could be another problem on gconode01
    * There may be a network problem?
 * If no data in the [python receiver](http://fluorometer.gconode01.dm.marine.ie/)
    * is it connecting to the correct moxa switch and port (configured in the [fluorometer_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/fluorometer_config.csv) file)
    * use telnet or similar to verify connection to fluorometer on gconode01
 * If python receiver seems ok, but no data on mqtt.marine.ie ...
    * perhaps it is not a fluorometer specific problem?
    * could be a problem with the kafka cluster?
    * could be a problem with mirrormaker on kafka02
    * could be a problem with the small kafka (in docker) node on gconode01?
    * could be a full disk or some other problem on gconode01
 * if python receiver seems ok, but no data in [erddap](https://erddap.marine.ie/erddap/tabledap/galway_obs_fluorometer.htmlTable?instrument_id%2Ctime%2Cchl_count%2Cclock_date%2Cclock_time%2Cdepth%2Cfluorescence_wavelength%2Clatitude%2Clongitude%2Cntu_count%2Cthermistor%2Cturbidity_wavelength%2Cturbidity%2Cchlorophyll&time%3E=now-1hour&orderByMax(%22time%22))
    * if the data is showing in [mqtt.marine.ie](https://mqtt.marine.ie) then it's not a problem with kafka.
    * could be a problem with cassandra
    * could be a problem in [node-red](http://node-red.dm.marine.ie/#flow/98c8a25b.90882)