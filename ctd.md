### After a redeployment
 * Update [ctd_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/ctd_config.csv)
 * Then power cycle the device.
 * The [ctd commands](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/ctd_config.txt) are sent to the device after a power cycle (if enabled in previously linked ctd_config.csv file).

### Data problems...
 * Is data appearing on the windows app? It means the device is working
 * If the [python receiver](http://ctd.gconode01.dm.marine.ie/) cannot be reached...
    * gconode01 might not be running?
    * is the ctd collector showing ok in supervisord?
    * there might be a problem with supervisord on gconode01?
    * there could be another problem on gconode01
    * There may be a network problem?
 * If no data in the [python receiver](http://ctd.gconode01.dm.marine.ie/)
    * is it connecting to the correct moxa switch and port (configured in the [ctd_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/ctd_config.csv) file)
    * use telnet or similar to verify connection to ctd on gconode01
 * If python receiver seems ok, but no data on mqtt.marine.ie ...
    * perhaps it is not a ctd specific problem?
    * could be a problem with the kafka cluster?
    * could be a problem with mirrormaker on kafka02
    * could be a problem with the small kafka (in docker) node on gconode01?
    * could be a full disk or some other problem on gconode01
 * if python receiver seems ok, but no data in [erddap](https://erddap.marine.ie/erddap/tabledap/spiddal_obs_ctd.htmlTable?instrument_id%2Ctime%2Ccond%2Cdepth%2Clatitude%2Clongitude%2Cpress%2Csal%2Csoundv%2Ctemp%2Cttime%2Cdissolved_oxygen_ppm%2Cdissolved_oxygen_sat&time%3E=now-1hour&orderByMax(%22time%22))
    * if the data is showing in [mqtt.marine.ie](https://mqtt.marine.ie) then it's not a problem with kafka.
    * could be a problem with cassandra
    * could be a problem in [node-red](http://node-red.dm.marine.ie/#flow/bd49eeed.6e3a8)