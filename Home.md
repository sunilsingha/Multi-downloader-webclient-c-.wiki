Welcome to the Multi-downloader-webclient-c- wiki!

This codes needs a queue of download item. Maxthread defines the webclient instances running at same time.Once an item is downloaded the queue will be dequeue.
If download fails due to some network issues, it will try for 3 times.

```C#
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.IO;
using System.Linq;
using System.Net;
using System.Net.Mime;
using System.Threading;

namespace CustomerJourney
{
    public abstract class DamDownloader
    {
        public event EventHandler<ProgressArgs> UpdateDownloadProgress;

        public event EventHandler<ProgressArgs> OverallProgress;

        public event EventHandler DownloadCompleted;

        protected Queue<DownloadItem> _downloadUrls;

        protected float DownloadCounter;

        protected float DownloadQue;
       
        private string lockObj = "";
        private int processing = 0;
        private const int maxThreads = 4;
        private int processed = 0;
        public int totalCount = 0;

        private Queue<DownloadItem> downloadItems = new Queue<DownloadItem>();
        void GetContentDisposistion(Logger logger)
        {
            if (_downloadUrls.Any())
            {
                DownloadItem downloadItem = new DownloadItem(); ;

                DownloadItem tempDownloadItem = _downloadUrls.Dequeue();

                #region "To get downloaded file extension"
                string extension = string.Empty;
                try
                {
                    System.Net.ServicePointManager.ServerCertificateValidationCallback = (a, b, c, d) => { return true; };
                    WebRequest request = WebRequest.Create(tempDownloadItem.Url);
                    if (!string.IsNullOrWhiteSpace(param.Instance().Proxy))
                    {
                        request.Proxy = new WebProxy("http://" + param.Instance().Proxy, false);
                    }

                    WebResponse response = request.GetResponse();
                    string cpString = response.Headers["Content-Disposition"];
                    ContentDisposition contentDisposition = new ContentDisposition(cpString);
                    string filename = contentDisposition.FileName;
                    response.Close();

                    if (filename == null)
                    {
                        extension = cpString.Substring(cpString.LastIndexOf("."), cpString.Length - cpString.LastIndexOf("."));
                    }
                    else
                    {
                        extension = Path.GetExtension(filename);
                    }

                    downloadItem.Url = tempDownloadItem.Url;
                    downloadItem.Path = tempDownloadItem.Path + extension;
                    downloadItem.DamFileName = filename;
                    downloadItem.SapId = tempDownloadItem.SapId;

                    logger.LogOnlyInfile(string.Format("Url {0} - FileName - {1} Extension - {2}", tempDownloadItem.Url, filename, extension));

                    downloadItems.Enqueue(downloadItem);
                    GetContentDisposistion(logger);

                }
                catch (Exception ex)
                {
                    logger.LogOnlyInfile(String.Format("Error Getting ContentDispostion for {0}", tempDownloadItem.Url));
                    logger.LogException(ex);

                    if (tempDownloadItem.DownloadCounter <= 3)
                    {
                        logger.LogOnlyInfile(String.Format("Adding the failed response to Que again -{0} - Counter {1}", tempDownloadItem.SapId, tempDownloadItem.DownloadCounter));
                        tempDownloadItem.DownloadCounter++;
                        _downloadUrls.Enqueue(tempDownloadItem);
                    }
                    GetContentDisposistion(logger);
                }
                #endregion
            }
        }

        public void DownloadFile(Logger logger)
        {
            GetContentDisposistion(logger);

            if (DownloadCompleted != null)
            {
                if (DownloadCounter == DownloadQue)
                {
                    DownloadCompleted(this, null);
                    return;
                }
            }

            lock (lockObj)
            {
                for (int i = 0; !Interlocked.Equals(processing, maxThreads) && (downloadItems.Count > 0); i++)
                {
                    if (downloadItems.Any())
                    {
                        DownloadItem downloadItem = null;
                        try
                        {
                            downloadItem = downloadItems.Dequeue();
                            System.Net.ServicePointManager.ServerCertificateValidationCallback = (a, b, c, d) => { return true; };
                            WebClient wc = new WebClient();
                            wc.QueryString.Add("url", downloadItem.Url);
                            if (!string.IsNullOrWhiteSpace(param.Instance().Proxy))
                            {
                                wc.Proxy = new WebProxy("http://" + param.Instance().Proxy, false);
                            }
                            wc.DownloadProgressChanged += (s, e) =>
                            {
                                if (UpdateDownloadProgress != null)
                                {
                                    //UpdateDownloadProgress(this, new ProgressArgs(e.ProgressPercentage, DownloadCounter + "/" + DownloadQue + " Downloading " + e.BytesReceived + " - TotalBytes - " + e.TotalBytesToReceive));
                                    UpdateDownloadProgress(this, new ProgressArgs(e.ProgressPercentage, Convert.ToInt32((DownloadCounter * 100) / DownloadQue).ToString() + "%"));

                                }
                            };

                            wc.DownloadFileCompleted += (s, e) =>
                            {

                                Interlocked.Decrement(ref processing);
                                Interlocked.Increment(ref processed);

                                if (e.Error != null)
                                {
                                    // handle error
                                    logger.LogException(e.Error);
                                    if (System.IO.File.Exists(downloadItem.Path))
                                    {
                                        System.IO.File.Delete(downloadItem.Path);
                                        System.Threading.Thread.Sleep(3000);
                                    }
                                    if (downloadItem.DownloadCounter <= 3)
                                    {
                                        logger.LogOnlyInfile(String.Format("Adding the failed download request to Que again -{0} - Counter {1}", downloadItem.SapId, downloadItem.DownloadCounter));
                                        downloadItem.DownloadCounter++;
                                        downloadItems.Enqueue(downloadItem);
                                    }
                                    else
                                    {
                                        DownloadCounter++;
                                    }
                                }
                                else
                                {
                                    if (OverallProgress != null)
                                    {
                                        DownloadCounter++;
                                        logger.LogOnlyInfile("Downloaded - " + wc.QueryString[0].ToString());
                                        OverallProgress(this, new ProgressArgs((int)((DownloadCounter / DownloadQue) * 100), DownloadCounter + "/" + DownloadQue));
                                    }
                                }
                                if (e.Cancelled)
                                {
                                    // handle cancelled scenario
                                    logger.LogOnlyInfile("Download Cancelled - " + wc.QueryString.ToString());
                                }
                                if (UpdateDownloadProgress != null)
                                {
                                    UpdateDownloadProgress(this, new ProgressArgs(100, DownloadCounter + "/" + DownloadQue));
                                }


                                DownloadFile(logger);

                            };

                            Interlocked.Increment(ref processing);
                            wc.DownloadFileAsync(new Uri(downloadItem.Url), downloadItem.Path);

                        }
                        catch (Exception e)
                        {
                            logger.LogOnlyInfile(String.Format("Error downloading from {0}", downloadItem.Url));
                            logger.LogException(e);

                            if (System.IO.File.Exists(downloadItem.Path))
                            {
                                System.IO.File.Delete(downloadItem.Path);
                                System.Threading.Thread.Sleep(3000);
                            }
                            if (downloadItem.DownloadCounter <= 3)
                            {
                                logger.LogOnlyInfile(String.Format("Adding the failed download request to Que again -{0} - Counter {1}", downloadItem.SapId, downloadItem.DownloadCounter));
                                downloadItem.DownloadCounter++;
                                downloadItems.Enqueue(downloadItem);
                            }
                            else
                            {
                                DownloadCounter++;
                            }
                            DownloadFile(logger);
                        }
                    }
                }
            }

        }
    }

    public class ProgressArgs : EventArgs
    {
        int _PercentageCompleted;
        string _status;

        public ProgressArgs(int PercentageCompleted, string status)
        {
            _PercentageCompleted = PercentageCompleted;
            _status = status;
        }

        public int PercentageCompleted { get { return _PercentageCompleted; } }
        public string Status { get { return _status; } }

    }


    public class DownloadItem
    {
        public String Url { get; set; }

        public string Path { get; set; }

        public string DamFileName { get; set; }

        public string SapId { get; set; }

        public int DownloadCounter { get; set; }
    }


}

```