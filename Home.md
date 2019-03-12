namespace MessagingService
{
    
        /// <summary>
        /// General purpose status object for error status and description
        /// </summary>
        public class Status
        {
            /// <summary>
            /// Construct a success status
            /// </summary>
            public static Status OK => new Status();

            /// <summary>
            /// Construct a failure status
            /// </summary>
            public static Status Error => new Status(StatusCode.Failure);

            protected int code;

            // Default constructor set for success
            public Status()
            {
                code = 0;
            }

            // Initialise with error code
            public Status(StatusCode code)
            {
                this.code = (int)code;
            }

            // Initialise with error code
            public Status(uint code)
            {
                this.code = (int)code;
            }

            public Status(Status other)
            {
                code = other.code;
            }

            /// <summary>
            /// Returns true if operation was successful
            /// </summary>
            public bool IsOK => code == 0;

            /// <summary>
            /// Returns true if operation failed
            /// </summary> 
            public bool IsErr => code != 0;

            /// <summary>
            /// Returns the error code
            /// </summary>
            public int ErrorCode => code;

            /// <summary>
            /// Returns the success/failure description
            /// </summary>
            public string Description
            {
                get
                {
                    if (Enum.IsDefined(typeof(StatusCode), code))
                        return ((StatusCode)code).Description();

                    return "Unknown Status";
                }
            }

            // Implicitly converts error code to status
            public static implicit operator Status(StatusCode err)
            {
                return new Status(err);
            }

            // Implicitly converts error code to int
            public static implicit operator int(Status status)
            {
                return status.code;
            }

            public static bool operator ==(Status s1, Status s2)
            {
                if (ReferenceEquals(s1, null) && ReferenceEquals(s2, null)) return true;
                if (ReferenceEquals(s1, null) || ReferenceEquals(s2, null)) return false;
                return s1.Equals(s2);
            }

            public static bool operator !=(Status status1, Status status2)
            {
                return !(status1 == status2);
            }

            public override bool Equals(object rhs)
            {
                if (rhs is Status r)
                    return code == r.code;

                return false;
            }

            public override int GetHashCode()
            {
                return code;
            }

            public override string ToString()
            {
                return code == 0 ? Description : $"StatusCode [{code}], Desc [{Description}]";
            }
        }
    
}
using MessagingService;

namespace MessagingService
{
    
        public enum StatusCode
        {
            //
            // generic success/failure codes
            //

            Success = 0,
            Failure = 1,
            GeneralServiceException = 2,

            //
            // qcore messaging error codes
            //

            NoTransport = 100,
            NoSource = 101,
            NoTopic = 102,
            RateLimiting = 103,
            SendFailure = 104,
            RequestNotFound = 105,
            SendQueued = 106,
            Disconnecting = 107,
            TransportDisconnected = 108,
            WouldBlock = 109,
            TooLarge = 110,
            RequestTimedOut = 111,

            //
            // client api errors
            //

            NotLoggedIn = 200,
            AlreadyLoggedIn = 201,
            LoginFailure = 202,
            SubscriptionFailure = 203,
            LogoutFailure = 204,
            SessionNotFound = 205,
            InvalidConnectionState = 206,
            InvalidSession = 207,
            CallbackMissing = 208,

            //
            // Security service errors
            //

            SecurityKeyExchangeFailure = 300,
            SecurityInvalidCredentials = 301,
            SecurityPasswordChangeFailure = 302,
            SecurityUserUnknown = 303,
            SecurityUserInactive = 304,
            SecurityPermissionDenied = 305,
            SecurityEntitlementDenied = 306,
            SecurityGroupUnknown = 307,
            SecurityGroupInactive = 308,
            SecurityAccountUnknown = 309,
            SecurityAccountInactive = 310,
            SecurityAccountGroupUnknown = 311,
            SecurityAccountGroupInactive = 312,
            SecurityEntitlementUnknown = 313,
            SecurityCheckFailure = 314,

            //
            // Internal database errors
            //

            DatabaseGeneralError = 400,
            DatabaseConnectionLost = 401,
            DatabaseFailedToPersist = 402,
            DatabaseNotInTransaction = 403,
            DatabaseOptimisticObjectChanged = 404,
            DatabaseObjectAlreadyExists = 405,

            //
            // Trade
            //

            TradeRejectedAsDuplicate = 500,
            TradeInvalidAccount = 501,
            TradeInvalidCheckpoint = 502,
            TradeMalformed = 503,
            TradeStateAlreadyChanged = 504,
            TradeStateInvalidTransition = 505,
            TradeRejectedAsBackdated = 506,
            TradeAlreadyBooked = 507,
            TradeIdNotFound = 508,
            TradeInvalidModification = 509,

            //
            // Position
            //

            PositionAccountNotReady = 600,
            PositionInvalidAccount = 601,

            //
            // Product
            //

            ProductNoChange = 700,

            //
            // Order
            //

            OrderInvalidAccount = 800,
            OrderIdNotFound = 801,

            //
            // Launchd
            //

            LaunchInsufficientPermissions = 1000,
            LaunchFailedToLaunch = 1001,
            LaunchUnknownProcess = 1002,

            //
            // controld
            //

            ControlUnknownProcess = 1100,

        };

  }

public static class EnumExtensions
{
    public static string Description(this StatusCode status)
    {
        switch (status)
        {
            case StatusCode.Success:
                return "The operation was successful";
            case StatusCode.Failure:
                return "The operation failed";
            case StatusCode.GeneralServiceException:
                return "Unhandled general service exception";
            case StatusCode.NoTransport:
                return "No transport found";
            case StatusCode.NoSource:
                return "No source found";
            case StatusCode.NoTopic:
                return "No topic found";
            case StatusCode.RateLimiting:
                return "Context is currently rate limited";
            case StatusCode.SendFailure:
                return "Sending failed";
            case StatusCode.RequestNotFound:
                return "The specified request could not be found";
            case StatusCode.SendQueued:
                return "Transport has a send in progress waiting to be completed";
            case StatusCode.Disconnecting:
                return "Transport is disconnecting";
            case StatusCode.TransportDisconnected:
                return "Transport is disconnected";
            case StatusCode.WouldBlock:
                return "The send operation would block";
            case StatusCode.TooLarge:
                return "The message is too large to send";
            case StatusCode.RequestTimedOut:
                return "The request has timed out";
            case StatusCode.NotLoggedIn:
                return "You are not currently logged in";
            case StatusCode.AlreadyLoggedIn:
                return "You are already logged in";
            case StatusCode.LoginFailure:
                return "The login failed";
            case StatusCode.SubscriptionFailure:
                return "Failed to subscribe to the requested topic";
            case StatusCode.SecurityKeyExchangeFailure:
                return "Key Exchange Failed";
            case StatusCode.SecurityInvalidCredentials:
                return "Invalid username or password";
            case StatusCode.SecurityPasswordChangeFailure:
                return "Failed to change user password";
            case StatusCode.SecurityUserUnknown:
                return "User is not present in DB";
            case StatusCode.SecurityUserInactive:
                return "User is inactive";
            case StatusCode.SecurityPermissionDenied:
                return "Permission denied by security service";
            case StatusCode.SecurityEntitlementDenied:
                return "Entitlement denied by security service";
            case StatusCode.SecurityGroupUnknown:
                return "User Group not present in DB";
            case StatusCode.SecurityGroupInactive:
                return "User Group inactive";
            case StatusCode.SecurityAccountUnknown:
                return "Account not present in DB";
            case StatusCode.SecurityAccountInactive:
                return "Account is inactive";
            case StatusCode.SecurityAccountGroupUnknown:
                return "Account Group is not present in DB";
            case StatusCode.SecurityAccountGroupInactive:
                return "Account Group inactive";
            case StatusCode.SecurityEntitlementUnknown:
                return "Unknown Entitlement";
            case StatusCode.SecurityCheckFailure:
                return "Security check failed to complete";
            case StatusCode.DatabaseGeneralError:
                return "General database error";
            case StatusCode.DatabaseConnectionLost:
                return "Database connection was lost";
            case StatusCode.DatabaseFailedToPersist:
                return "Database failed to persist";
            case StatusCode.DatabaseNotInTransaction:
                return "Database operation not in transaction";
            case StatusCode.DatabaseOptimisticObjectChanged:
                return "Database object already changed";
            case StatusCode.DatabaseObjectAlreadyExists:
                return "Database object already exists";
            case StatusCode.SessionNotFound:
                return "Session not found";
            case StatusCode.InvalidConnectionState:
                return "Connection state is invalid for the operation";
            case StatusCode.InvalidSession:
                return "Invalid Session";
            case StatusCode.CallbackMissing:
                return "Callback not supplied for operation";
            case StatusCode.TradeRejectedAsDuplicate:
                return "Trade rejected as duplicate of another with same trade id or checkpoint";
            case StatusCode.TradeInvalidAccount:
                return "Trade account was invalid";
            case StatusCode.TradeInvalidCheckpoint:
                return "Trade checkpoint invalid";
            case StatusCode.TradeMalformed:
                return "Trade request was malformed";
            case StatusCode.TradeStateAlreadyChanged:
                return "Trade state already changed";
            case StatusCode.TradeRejectedAsBackdated:
                return "The trade was rejected as it was backdated";
            case StatusCode.TradeAlreadyBooked:
                return "The trade is a duplicate of one already booked";
            case StatusCode.PositionAccountNotReady:
                return "Position account not ready";
            case StatusCode.PositionInvalidAccount:
                return "Invalid position account";
            case StatusCode.OrderInvalidAccount:
                return "Invalid order account";
            case StatusCode.LaunchFailedToLaunch:
                return "Launch: failed to launch process";
            case StatusCode.LaunchInsufficientPermissions:
                return "Launch: insufficient permissions";
            case StatusCode.LaunchUnknownProcess:
                return "Launch: unknown process";
            case StatusCode.ControlUnknownProcess:
                return "Control service could not find process";
            default:
                return $"unknown error [{(int)status}]";
        }
    }
}

namespace netmq_mw
{
    // TODO : See if we need separate class for Server and Client Context to have clear roles and responsibilities
    // we can have scenraio where server will need both publisher and subscription role
    public class NetMqMessagingContext : IMessagingContext
    {
        Dictionary<string, int> messageCache = new Dictionary<string, int>();
        Dictionary<ulong, Action<byte[]>> requestCallBacks = new Dictionary<ulong, Action<byte[]>>();
        private PublisherSocket publisherSocket; // Used by Server publisher
        private ResponseSocket responseSocket;// Used by Server Response socket

        private RequestSocket requestSocket;// Used by Client request
        private SubscriberSocket subcriberSocket;// Used by Client request

        
        public NetMqMessagingContext(ContextType contextType,List<string> topics)
        {
            if (contextType == ContextType.PUB_RESP)
            {
                Console.BackgroundColor = ConsoleColor.DarkGreen;
                Console.ForegroundColor = ConsoleColor.White;
                // Initialize topics
                foreach (var topic in topics)
                {
                    messageCache.Add(topic, 1);
                }
                InitializeServer();
                
            }
            else
            {
                Console.BackgroundColor = ConsoleColor.DarkGray;
                Console.ForegroundColor = ConsoleColor.White;
                Task t = new Task(()=>InitializeClient(topics));
                t.Start();
            }
        }

        private void InitializeClient(List<string> topics)
        {
            // Create and connect SUB socket
            subcriberSocket = new SubscriberSocket();
            subcriberSocket.Connect("tcp://127.0.0.1:5001");
            
            // Receive Sync messages, ideally we will queue these messages while taking the snapshot and use uniqiue way of identifying the message and throw away
            subcriberSocket.ReceiveReady += subcriptionReceived;

            requestSocket = new RequestSocket();
            requestSocket.Connect("tcp://127.0.0.1:5002");
            requestSocket.ReceiveReady += replyReceived;
            
            using (var poller = new NetMQPoller { subcriberSocket, requestSocket })
            {
                poller.Run();
            }
            
        }

        private void InitializeServer()
        {
            publisherSocket = new PublisherSocket();
            responseSocket = new ResponseSocket();
            {
                publisherSocket.Bind("tcp://*:5001"); // binds the local ip address to port 5001

                Random r = new Random(2);

                responseSocket.Bind("tcp://*:5002");
                responseSocket.ReceiveReady += responseSocket_ReceiveReady;

                var timer = new NetMQTimer(TimeSpan.FromSeconds(1));

                timer.Elapsed += (s, a) =>
                {
                    foreach (var _key in messageCache.ToArray())
                    {
                        messageCache[_key.Key] = r.Next(2, 1000);

                        // ReSharper disable once AccessToDisposedClosure
                        publisherSocket.SendFrame(_key.Key, true);

                        // ReSharper disable once AccessToDisposedClosure
                        publisherSocket.SendFrame(BitConverter.GetBytes(messageCache[_key.Key]), false);

                    }

                };


                using (var poller = new NetMQPoller { publisherSocket, responseSocket, timer })
                {
                    poller.Run();
                }
            }
        }

        private void replyReceived(object sender, NetMQSocketEventArgs e)
        {
            var replyMsg = e.Socket.ReceiveFrameString();
            var requestIdBytes = e.Socket.ReceiveFrameBytes();
            var bytes = e.Socket.ReceiveFrameBytes();
            var reqId = BitConverter.ToUInt64(requestIdBytes);
            Console.WriteLine(
                $"Received reply on topic {replyMsg} with value of {BitConverter.ToInt32(bytes)} and RequestId {BitConverter.ToUInt64(requestIdBytes)} ");

            if (requestCallBacks.TryGetValue(reqId, out var callBack))
            {
                callBack(bytes);
            }
        }

        private void subcriptionReceived(object sender, NetMQSocketEventArgs e)
        {
            var topicPath = e.Socket.ReceiveFrameString();
            var bytes = subcriberSocket.ReceiveFrameBytes();
            Console.WriteLine($"Received subscription message on topic {topicPath} with value of {BitConverter.ToInt32(bytes)} ");
            if (observers.TryGetValue(topicPath, out var list))
            {
                foreach (var observer in list)
                {
                    observer.OnNext(bytes);
                }
            }
        }

        private readonly Dictionary<string, List<IObserver<byte[]>>> observers = new Dictionary<string, List<IObserver<byte[]>>>();
        
        private void responseSocket_ReceiveReady(object sender, NetMQSocketEventArgs e)
        {
            // we got a new snapshot request, let's send the response back
            var reqMsg = e.Socket.ReceiveFrameString();
            byte[] requestIdBytes = e.Socket.ReceiveFrameBytes();
           // var requestId = BitConverter.ToUInt64(requestIdBytes);
            if (messageCache.TryGetValue(reqMsg, out var val))
            {
                e.Socket.SendFrame(reqMsg, true);
                e.Socket.SendFrame(requestIdBytes, true);
                // send the response back here
                e.Socket.SendFrame(BitConverter.GetBytes(messageCache[reqMsg]), false);
            }
        }

       

        public Status Subscribe(string path, IObserver<byte[]> observer)
        {
            if(observers.TryGetValue(path, out var list))
            {
                list.Add(observer);
            }
            else
            {
                list = new List<IObserver<byte[]>>();
                list.Add(observer);
                observers.Add(path,list);
                subcriberSocket.Subscribe(path);
            }
            return Status.OK;
        }

        public bool Unsubscribe(string path, IObserver<byte[]> observer)
        {
            throw new NotImplementedException();
        }

        public Status Publish(string path, byte[] bytes)
        {
            try
            {
                publisherSocket?.SendFrame(path);
                publisherSocket?.SendFrame(bytes);
            }
            catch (Exception) 
            {
                // TODO log it 
                return Status.Error;
            }
            return Status.OK;
        }
        
        private ulong requestId = 1;
        public Status Request(string path, byte[] bytes, Action<byte[]> callback, Action<ulong> onTimeout, TimeSpan timeout, out ulong rid,
            object tag = null)
        {
            requestId++;
            rid = requestId;
            requestCallBacks.Add(requestId,callback);
            requestSocket.SendFrame(path,true);
            requestSocket.SendFrame(BitConverter.GetBytes(rid));

            return Status.OK;
        }

        public Status Reply(ulong requestId, byte[] data, bool isFinal)
        {
            throw new NotImplementedException();
        }

      
    }
}
namespace PubServer
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> topics = new List<string>();
            topics.Add("Topic_A");
            topics.Add("Topic_B");
            topics.Add("Topic_C");
            NetMqMessagingContext serverContext = new NetMqMessagingContext(ContextType.PUB_RESP,topics);   
        }
    }
}
namespace SubClient
{
    class Program:IObserver<byte[]>
    {
        static void Main(string[] args)
        {
            Program p = new Program();
            List<string> topics = new List<string>();
            topics.Add("Topic_A");
            
            IMessagingContext clientContext = new NetMqMessagingContext(ContextType.SUB_REQ, topics);
            // TODO : cleaner way to know if Messaging service is ready, may be callback for readiness
            Thread.Sleep(5000);
            foreach (var topic in topics)
            {
                // we should always subscribe first and queue up the messages while waiting for snapshot
                clientContext.Subscribe(topic, p);
                clientContext.Request(topic, null, p.replyCallBack, null, new TimeSpan(), out var id, null);
            }
            Console.ReadKey();

        }

        public void replyCallBack(byte[] data)
        {
            Console.WriteLine($"Reply received with value of {BitConverter.ToInt32(data)}");
        }

        public void OnCompleted()
        {
            throw new NotImplementedException();
        }

        public void OnError(Exception error)
        {
            throw new NotImplementedException();
        }

        public void OnNext(byte[] value)
        {
            Console.WriteLine($"Recieved notification with value of {BitConverter.ToInt32(value)}");
        }
    }
}
