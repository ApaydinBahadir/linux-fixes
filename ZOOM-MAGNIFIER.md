## Magnifier Zoom Scroll Fix

This code fixes the zoom magnifier in Linux Mint. By default, the Linux Mint magnifier zoom is not smooth. This code changes that behavior and makes zoom scrolling smooth.

You need to change a function in Linux Mint. The file is located at: /usr/share/cinnamon/js/ui/magnifier.js The function to replace is: setMagFactor

Before doing change you may wanna do a backup for file.  
After doing change alt+f2 and r will make it work. Or you can restart system.  
This code is up to user, do whatever you wanna do and all responsibility is yours.

```
    setMagFactor: function(xMagFactor, yMagFactor) {
        this._initialize();

        this._targetZoomX = xMagFactor;
        this._targetZoomY = yMagFactor;

        if (!this._currentZoomX) this._currentZoomX = xMagFactor;
        if (!this._currentZoomY) this._currentZoomY = yMagFactor;

        if (this._zoomLoopId) return;

        let smoothLoop = Lang.bind(this, function() {
            let zr = this.getZoomRegions()[0];
            if (!zr) {
                this._zoomLoopId = 0;
                return false;
            }

            // DÜZELTME 2: 'let' eklendi
            let dx = this._targetZoomX - this._currentZoomX;
            let dy = this._targetZoomY - this._currentZoomY;

            if (Math.abs(dx) < 0.001 && Math.abs(dy) < 0.001) {
                zr.setMagFactor(this._targetZoomX, this._targetZoomY);
                this._currentZoomX = this._targetZoomX;
                this._currentZoomY = this._targetZoomY;
                this._zoomLoopId = 0;

                if (this.update_mag_id > 0) {
                    Mainloop.source_remove(this.update_mag_id);
                    this.update_mag_id = 0;
                }

                this.update_mag_id = Mainloop.timeout_add(1000, Lang.bind(this, this._write_back_mag_factor, this._targetZoomX));
                
                return false;
            }

            let speed = 0.15;

            this._currentZoomX += dx * speed;
            this._currentZoomY += dy * speed;

            zr.setMagFactor(this._currentZoomX, this._currentZoomY);

            return true;
        });

        this._zoomLoopId = Mainloop.timeout_add(16, smoothLoop);
    },
```