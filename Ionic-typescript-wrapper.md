There is no official ts wrapper for this plugin, but if you want, you can copy this into your project and use it as a wrapper.

```ts
import { Observable, Subject, ReplaySubject } from 'rxjs';

declare let CordovaWebsocketPlugin: any;

export class CordovaWebSocket {
	private _wsReceiveObserver: Subject<any> = new ReplaySubject<string>();
	private _wsCloseObserver: Subject<any> = new Subject<CordovaWebSocketResult>();
	private _wsOptions: CordovaWebSocketOptions;
	private _wsId: string;
	public isOpen = false;
	public url: string;

	constructor(options: CordovaWebSocketOptions) {
		this._wsOptions = options;
	}

	private _handleWsEvent(event: any) {
		const eventType = event.callbackMethod;
		switch (eventType) {
			case 'onMessage':
				if (this.isOpen) {
					this._wsReceiveObserver.next(event.message);
				}
				break;
			case 'onClose':
			case 'onFail':
				this.isOpen = false;
				this.url = '';
				const closeEvent: CordovaWebSocketResult = {
					code: event.code,
					reason: event.reason,
					exception: event.exception,
				};
				this._wsCloseObserver.next(closeEvent);
				break;
		}
	}

	async connect(): Promise<CordovaWebSocketResult> {
		const self = this;
		return new Promise<CordovaWebSocketResult>((resolve, reject) => {
			CordovaWebsocketPlugin.wsConnect(
				self._wsOptions,
				(ev) => self._handleWsEvent(ev),
				(success) => {
					self._wsId = success.webSocketId;
					self.isOpen = true;
					self.url = self._wsOptions.url;
					const result: CordovaWebSocketResult = {
						code: success.code,
					};
					resolve(result);
				},
				(error) => {
					self._wsId = error.webSocketId;
					self.isOpen = false;
					const result: CordovaWebSocketResult = {
						code: error.code,
						reason: error.reason,
						exception: error.exception,
					};
					reject(result);
				},
			);
		});
	}

	send(message: string) {
		if (this.isOpen && this._wsId != undefined) {
			CordovaWebsocketPlugin.wsSend(this._wsId, message);
		}
	}

	close(code: number, reason: string) {
		if (this.isOpen && this._wsId != undefined) {
			if (code == undefined) {
				code = 1000;
			}
			if (reason == undefined) {
				reason = '';
			}
			this.isOpen = false;
			this.url = '';
			CordovaWebsocketPlugin.wsClose(this._wsId, code, reason);
		}
	}

	public get onMessage(): Observable<string> {
		return <Observable<any>>this._wsReceiveObserver;
	}
	public get onClose(): Observable<CordovaWebSocketResult> {
		return <Observable<any>>this._wsCloseObserver;
	}
}

export interface CordovaWebSocketResult {
	code: number;
	reason?: string;
	exception?: string;
}

export interface CordovaWebSocketOptions {
	url: string;
	timeout?: number;
	pingInterval?: number;
	headers?: object;
	acceptAllCerts?: boolean;
}
```