%close all;
% clear all;
Fosc=250.0*1e6; %245.76*1e6
Fs=Fosc/2;%(245.76*1e6)/2;%8000
NoofSamples=128;
FFTsize=2*NoofSamples;
NoofFFTCores=4;
%FreqinOneBin=Fs/FFTsize;
A=1.25;
RampaSayisi=2;
complex_signal=0;
% For dongusu ile degistirilecekler
SNR_dB=+2; %dB;
Fc=[25 30 35]*1e6; %12.5*1e6;%Fs/4;
BW=[15 20 25]*1e6;
%alpha=15:5:60;
%theta=90-alpha; %alpha; %90-alpha;
%BW=FreqinOneBin*32;
Tm=19.4e-6;
RampTypeStrings = {'RampDown', 'RampUp'};
%lengththeta = length(theta);

% Sinyale ait dosyanın ismi icin gerekli bilgilerin uretimi
fmcw_Fs=floor(Fs/1e6);
fmcw_Tm=floor(Tm*1e6);% =NoofSamples

SignalType_Normal=0;
SignalType_NoiseOnly=1;
SignalType_9dB=2;
SignalType=SignalType_Normal;

if SignalType==SignalType_NoiseOnly
    sigNum_Range= 1:1;
    SNR_dB_Range=-100:-1:-100;
    rnloopidx_Range=1:1000;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_NOISEONLY';
elseif SignalType==SignalType_9dB
    sigNum_Range = 1:lengththeta;
    SNR_dB_Range=9:3:9;
    rnloopidx_Range=1:10;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_9dB';
elseif SignalType==SignalType_Normal
    Fc_Range=1:length(Fc);
    %sigNum_Range = 1:lengththeta;
    BW_Range=1:length(BW);
    RampType_Range=1:1:2;
    SNR_dB_Range=+2:-2:-10;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW';
    rnloopidx_Range=1:25;
end

if complex_signal==0
    SigComplexityStr='RealSignals';
elseif complex_signal==1
    SigComplexityStr='ComplexSignals';
end

% if RampaSayisi==1
%     BW=(tan(alpha*pi/180)*Fs/2)*NoofFFTCores/(FFTsize/2);
%     %Tm=NoofSamples/Fs;%Tek ramp icin
%     t = 0:1/Fs:Tm;%Tek ramp icin
%     % alpha=atan((((BW/(Fs/2))*FFTsize))/NoofFFTCores)*180/pi
% elseif RampaSayisi==2
%     BW=(tan(alpha*pi/180)*Fs/2)*(NoofFFTCores/2)/(FFTsize/2);
%     Tm=(NoofSamples/2)/Fs;%Iki ramp icin
%     t = 0:1/Fs:(NoofSamples/2-1)/Fs;%Iki ramp icin
%     % alpha=atan((((BW/(Fs/2))*FFTsize))/(NoofFFTCores/2))*180/pi
% end
% BW_intermsofFs=BW/Fs;
% BW(:,:)=20e6;
% Tm=100e-6;
% t = 0:1/Fs:(NoofSamples-1)/Fs;%Tek ramp icin
t=0:1/Fs:Tm;

if RampaSayisi==1
    xwoN=zeros(length(t));
elseif RampaSayisi==2
    xwoN=zeros(2*length(t));
end
            
for FcNum = Fc_Range
    fmcw_Fc=floor(Fc(FcNum)/1e6);
    txtFcFolder = [TopFolderStr, '_', SigComplexityStr, '\Fc_',num2str(fmcw_Fc),'MHz\BW_'];
    for BWNum = BW_Range
        fmcw_BW=floor(BW(BWNum)/1e6);
        txtBWFolder = [txtFcFolder, num2str(fmcw_BW) 'MHz\'];
        for RampTypeNum = RampType_Range
            txtRampTypeFolder=[txtBWFolder, RampTypeStrings{RampTypeNum}];
            mkdir(txtRampTypeFolder);
            %txt0 = [TopFolderStr, '_', SigComplexityStr, '\S',num2str(theta(sigNum)),'_100\SNR_'];
            %% Sinyalin olusturulmasi
            if RampTypeNum == 1 %DownRamp
                if complex_signal==0
                    I=(A)*cos(2*pi*((Fc(FcNum)+BW(BWNum)/2)*t - (BW(BWNum)/(2*Tm))*(t.*t)));%Normalde sadece bu yani I var.
                    xwoN_oneRamp=I;
                elseif complex_signal==1
                    I=(A)*cos(2*pi*((Fc(FcNum)+BW(BWNum)/2)*t - (BW(BWNum)/(2*Tm))*(t.*t))) ;%I
                    Q=(A)*sin(2*pi*((Fc(FcNum)+BW(BWNum)/2)*t - (BW(BWNum)/(2*Tm))*(t.*t))) ;%Q
                    xwoN_oneRamp=I+1i*Q;
                end;
            else %UpRamp
                if complex_signal==0
                    I=(A)*cos(2*pi*((Fc(FcNum)-BW(BWNum)/2)*t + (BW(BWNum)/(2*Tm))*(t.*t)));%Normalde sadece bu yani I var.
                    xwoN_oneRamp=I;
                elseif complex_signal==1
                    I=(A)*cos(2*pi*((Fc(FcNum)-BW(BWNum)/2)*t + (BW(BWNum)/(2*Tm))*(t.*t))) ;%I
                    Q=(A)*sin(2*pi*((Fc(FcNum)-BW(BWNum)/2)*t + (BW(BWNum)/(2*Tm))*(t.*t))) ;%Q
                    xwoN_oneRamp=I+1i*Q;
                end;
            end
            %     xwoN_vhdl=round((xwoN/1.25)*8192);
            %     for idx=1:length(xwoN_vhdl)
            %         if xwoN_vhdl(idx) < -8192
            %             xwoN_vhdl(idx) = -8192;
            %         elseif xwoN_vhdl(idx) >= 8191
            %             xwoN_vhdl(idx) = 8191;
            %         end;
            %     end;
            %     xwoN=xwoN_vhdl;
            if RampaSayisi==1
                xwoN=xwoN_oneRamp;
            elseif RampaSayisi==2
                xwoN=[xwoN_oneRamp xwoN_oneRamp];
            end
            txt_xwoNFileName=['FMCW_', num2str(fmcw_Fs), '_', num2str(fmcw_Tm), '_', num2str(fmcw_Fc), '_', num2str(fmcw_BW), '_', RampTypeStrings{RampTypeNum}];
            txt_xwoNFilePath = [txtRampTypeFolder '\' txt_xwoNFileName];
            save(txt_xwoNFilePath, 'xwoN');
            fileID = fopen([txt_xwoNFilePath '.txt'],'w+');
            fprintf(fileID,'%3.5f\n',xwoN);
            fclose(fileID);
                    
            for SNR_dB=SNR_dB_Range
                % Klasorun ilk ismine sinyalin SNR_dB degerine gore ek yapilmasi
                txtFolder = [txtRampTypeFolder,  '\SNR_', num2str(SNR_dB), 'dB'];
                mkdir(txtFolder);
                %% farklı gurultulerin uretimi
                for rnloopidx=rnloopidx_Range %100 % random noise loop index
                    disp(['FMCW signal generate processing: Fc_', num2str(fmcw_Fc), 'MHz\BW_', num2str(fmcw_BW) 'MHz\', RampTypeStrings{RampTypeNum}, '\SNR_', num2str(SNR_dB), 'dB\rnloopidx: ' num2str(rnloopidx)]);
                    %% Adding required noise level
                    [a, b]=size(xwoN);
                    SNR=10^(SNR_dB/10);
                    NoisePowerIndB=10*log10(A^2/(2*SNR)); %calculate Noise power in dB for WGN function
                    if complex_signal==0
                        noise=wgn(a,b,NoisePowerIndB); %calculate noise at specified SNR
                    elseif complex_signal==1
                        noise=wgn (a,b,NoisePowerIndB, 'complex'); %calculate noise at specified SNR
                    end
                    xwN=xwoN+noise; %add noise to I
                    MaxOfxwN=max(abs(xwN));               
                    xwNNominal=A*(xwN/MaxOfxwN);
                    %% Saving the signals in a mat file: FMCW_Fc_Fs_theta_Tm_rnloopidx
                    txtSigFileName=['FMCW_', num2str(fmcw_Fs), '_', num2str(fmcw_Tm), '_', num2str(fmcw_Fc), '_', num2str(fmcw_BW), '_', RampTypeStrings{RampTypeNum}, '_',num2str(rnloopidx, '%03d')];
                    txtFilePath = [txtFolder '\' txtSigFileName];
                    save(txtFilePath, 'xwNNominal');
                    fileID = fopen([txtFilePath '.txt'],'w+');
                    fprintf(fileID,'%3.5f\n',xwNNominal);
                    fclose(fileID);
                end % for rnloopidx=rnloopidx_Range
            end % for SNR_dB=SNR_dB_Range
        end % for RampTypeNum = RampType_Range
    end % for BWNum = BW_Range
end % for FcNum = Fc_Range

