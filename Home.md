`fdfasdfasdfasd`    app.factory("authInterceptor", function ($rootScope, $q, $window) {
        return {
            request: function (config) {
                config.headers = config.headers || {};
                if ($window.sessionStorage.token) {
                    config.headers.authorization = $window.sessionStorage.token;
                }
                return config;
            },
            responseError: function(response) {
                if (response && (response.status === 401 || response.status === 403)) {
                    if ($window.sessionStorage.token) {
                        console.log("ERROR:", response)
                        delete $window.sessionStorage.token;
                        $rootScope.preloader = {
                            title: "Logging out...",
                            description: "Session is expired"
                        }
                        $window.location = "/";
                    }
                }
                return $q.reject(response);
            },

            response: function (response) {
                //console.log("RESPONSE:", response);
                if (response.status === 401 || response.status === 403) {
                    // handle the case where the user is not authenticated
                }
                return response || $q.when(response);
            }
        };
    });

    app.config(function ($httpProvider) {
        $httpProvider.interceptors.push('authInterceptor');
    });
`