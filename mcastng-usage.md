
mcastng -c /usr/local/etc/mcastng.cfg -b
sample config file (mcastng.cfg-sample) included in distribution

echo "mcastng_enable=\"YES\"" >> /etc/rc.conf

/usr/local/etc/rc.d/mcastng start